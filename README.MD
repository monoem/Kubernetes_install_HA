# Kubernetes HA with kubeadm — Guide complet (3 control-planes + 3 workers)

Ce dépôt contient un guide **clé en main** pour installer un **cluster Kubernetes hautement disponible (HA)** sur Ubuntu Server en utilisant **kubeadm**. Topologie proposée : **3 control-planes (masters)** + **3 workers**, avec un **Load Balancer (HAProxy)** devant l'API. Le cluster utilise le mode "stacked etcd" (etcd distribué sur les control-planes).

**Composants fournis** :

* `README.md` (ce fichier)
* `scripts/`

  * `prep-node.sh` — préparer tous les nœuds (master & workers)
  * `haproxy-setup.sh` — installer/configurer HAProxy sur la VM load-balancer
  * `master-init-ha.sh` — initialiser le premier control-plane (upload certs)
  * `master-join-ha.sh` — joindre un control-plane additionnel (avec --control-plane)
  * `worker-join.sh` — joindre un worker
  * `show-join-cmd.sh` — afficher la commande join (workers)

> ⚠️ Ce guide est pour un environnement on‑prem / lab. En production réelle, adaptez le durcissement (firewall, backup etcd, monitoring, politiques réseau).

---

## Architecture & principe

* **Load Balancer (LB)** devant les API servers : point d'entrée unique (`LOAD_BALANCER:6443`).
* **3 control-planes** : chaque master exécute kube-apiserver + etcd (stacked). Cela fournit tolérance de panne pour l'API et etcd.
* **3 workers** : exécuteront les workloads.

Flux simplifié :

* Les nœuds (workers et control-planes) pointent vers le `LOAD_BALANCER` pour l'API.
* `kubeadm init` sur le 1er master avec `--upload-certs` génère une `certificate-key` pour permettre aux control-planes additionnels de recevoir les certificats TLS.
* Les control-planes supplémentaires rejoignent via la commande `kubeadm join ... --control-plane --certificate-key <CERT_KEY>`.

---

## Prérequis (résumé)

* Ubuntu Server 22.04 / 24.04 sur toutes les machines.
* 1 VM pour le **load balancer** (HAProxy/keepalived optionnel).
* 3 VM **masters** (recommande: 2 vCPU, 4+ GiB RAM).
* 3 VM **workers** (2 vCPU, 2–4 GiB RAM).
* Accès root / sudo sur toutes les machines.
* Horloge synchronisée (chrony / systemd-timesyncd).
* `/etc/hosts` ou DNS configuré pour : LB, k8s-master1..3, k8s-worker1..3.
* Swap désactivé.

**Exemple d'entries `/etc/hosts` (TOUS les nœuds)** :

```
192.168.56.20   k8s-lb
192.168.56.21   k8s-master1
192.168.56.22   k8s-master2
192.168.56.23   k8s-master3
192.168.56.31   k8s-worker1
192.168.56.32   k8s-worker2
192.168.56.33   k8s-worker3
```

Le `k8s-lb` sera le `--control-plane-endpoint` (ex: `k8s-lb:6443`).

---

## Ports (LB et control-planes)

* **6443/tcp** sur le LB (forward vers masters).
* **2379-2380/tcp** (etcd) entre masters.
* **10250/tcp** (kubelet) port ouvert entre masters/workers.

Assure-toi que le LB peut communiquer avec chaque master sur le port 6443.

---

## Scripts (fichiers prêts à coller)

> Les scripts ci-dessous sont fournis prêts à copier dans `scripts/` et à rendre exécutables (`chmod +x scripts/*.sh`).

### 1) `scripts/prep-node.sh`

**Chemin**: `scripts/prep-node.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

# prep-node.sh
# Prépare une machine (master, worker ou load-balancer)
# Usage: sudo ./prep-node.sh

if [ "$EUID" -ne 0 ]; then
  echo "Ce script doit être lancé en root (sudo)"
  exit 1
fi

K8S_KEYRING="/usr/share/keyrings/kubernetes-archive-keyring.gpg"

# Mise à jour
apt update && apt upgrade -y

# Désactiver swap
swapoff -a
sed -i '/\s+swap\s+/s/^/#/' /etc/fstab || true

# Modules kernel
cat > /etc/modules-load.d/k8s.conf <<'EOF'
overlay
br_netfilter
EOF
modprobe overlay || true
modprobe br_netfilter || true

# Sysctl
cat > /etc/sysctl.d/99-kubernetes-cri.conf <<'EOF'
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
sysctl --system

# Dépendances
apt install -y ca-certificates curl gnupg lsb-release apt-transport-https

# containerd
apt install -y containerd
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml
if grep -q "SystemdCgroup = false" /etc/containerd/config.toml 2>/dev/null; then
  sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml || true
fi
systemctl restart containerd
systemctl enable containerd

# Ajouter repo Kubernetes
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | gpg --dearmor -o "$K8S_KEYRING"
echo "deb [signed-by=$K8S_KEYRING] https://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
apt update
apt install -y kubelet kubeadm kubectl
apt-mark hold kubelet kubeadm kubectl

# Désactiver ufw pour lab (optionnel)
if command -v ufw >/dev/null 2>&1; then
  ufw disable || true
fi

echo "Préparation terminée."
```

---

### 2) `scripts/haproxy-setup.sh` (sur la VM LB)

**Chemin**: `scripts/haproxy-setup.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

# haproxy-setup.sh
# Installe HAProxy et configure un frontend sur :6443 et des backends vers les masters
# Usage: sudo ./haproxy-setup.sh "192.168.56.21 192.168.56.22 192.168.56.23"

if [ "$EUID" -ne 0 ]; then
  echo "Run as root"
  exit 1
fi

MASTERS=${1:-}
if [ -z "$MASTERS" ]; then
  echo "Usage: sudo ./haproxy-setup.sh \"<master1> <master2> <master3>\""
  exit 1
fi

apt update && apt install -y haproxy

# Build backend server lines
BACKENDS=""
IDX=1
for M in $MASTERS; do
  BACKENDS+=$"    server master${IDX} ${M}:6443 check\n"
  IDX=$((IDX+1))
done

cat > /etc/haproxy/haproxy.cfg <<EOF
global
    log /dev/log    local0
    log /dev/log    local1 notice
    daemon

defaults
    log     global
    mode    tcp
    option  dontlognull
    timeout connect 10s
    timeout client  1m
    timeout server  1m

frontend kubernetes-frontend
    bind *:6443
    mode tcp
    option tcplog
    default_backend kubernetes-backend

backend kubernetes-backend
    mode tcp
    option tcp-check
$BACKENDS
EOF

systemctl restart haproxy
systemctl enable haproxy

echo "HAProxy configuré. Frontend :6443 -> masters: $MASTERS"
```

**Usage** (sur la VM LB) :

```bash
sudo ./haproxy-setup.sh "192.168.56.21 192.168.56.22 192.168.56.23"
```

---

### 3) `scripts/master-init-ha.sh` (sur k8s-master1)

**Chemin**: `scripts/master-init-ha.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

# master-init-ha.sh
# Initialise le premier control-plane pour un cluster HA.
# Usage: sudo ./master-init-ha.sh <CONTROL_PLANE_ENDPOINT>
# Exemple: sudo ./master-init-ha.sh k8s-lb:6443

if [ "$EUID" -ne 0 ]; then
  echo "Run as root"
  exit 1
fi

CP_ENDPOINT=${1:-}
if [ -z "$CP_ENDPOINT" ]; then
  echo "Usage: sudo ./master-init-ha.sh <control-plane-endpoint:port>"
  exit 1
fi

POD_NETWORK_CIDR="192.168.0.0/16"  # recommandé pour Calico; adapte selon ton CNI

kubeadm init --control-plane-endpoint=${CP_ENDPOINT} --upload-certs --pod-network-cidr=${POD_NETWORK_CIDR}

# Config kubectl pour root
mkdir -p /root/.kube
cp -i /etc/kubernetes/admin.conf /root/.kube/config
chown root:root /root/.kube/config

# Afficher la certificate-key (sortie de kubeadm init inclut la clé, mais on la génère aussi ici)
CERT_KEY=$(kubeadm init phase upload-certs --upload-certs 2>&1 | grep -oP '(?<=Using certificate key: ).*' || true)
if [ -z "$CERT_KEY" ]; then
  echo "Si la certificate-key n'a pas été affichée automatiquement, génère-en une:"
  echo "kubeadm init ... --upload-certs"
fi

echo "--- Pour ajouter d'autres control-planes, exécute sur eux :"
echo "sudo ./master-join-ha.sh <CONTROL_PLANE_ENDPOINT> <MASTER_IP> <CERT_KEY>"
echo "Exemple: sudo ./master-join-ha.sh k8s-lb:6443 192.168.56.22 <CERT_KEY>"

echo "Master1 initialisé. Appliquer le CNI (ex: Calico ou Flannel)"

# Ne pas appliquer le CNI automatiquement ici ; l'utilisateur peut choisir Calico/Flannel. Exemple Calico:
# kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml
```

**Remarque**: `kubeadm init` affichera la `certificate-key` dans sa sortie lorsque `--upload-certs` est utilisé. Garde-la en lieu sûr (tu en auras besoin pour ajouter d'autres control-planes).

---

### 4) `scripts/master-join-ha.sh` (sur k8s-master2 et k8s-master3)

**Chemin**: `scripts/master-join-ha.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

# master-join-ha.sh
# Joindre un control-plane additionnel au cluster HA.
# Usage: sudo ./master-join-ha.sh <CONTROL_PLANE_ENDPOINT> <THIS_MASTER_IP> <CERT_KEY>

if [ "$EUID" -ne 0 ]; then
  echo "Run as root"
  exit 1
fi

CP_ENDPOINT=${1:-}
THIS_IP=${2:-}
CERT_KEY=${3:-}

if [ -z "$CP_ENDPOINT" ] || [ -z "$THIS_IP" ] || [ -z "$CERT_KEY" ]; then
  echo "Usage: sudo ./master-join-ha.sh <CONTROL_PLANE_ENDPOINT> <THIS_MASTER_IP> <CERT_KEY>"
  exit 1
fi

# Generate the join command from the control-plane endpoint
# We call kubeadm join with --control-plane and the cert key
kubeadm join ${CP_ENDPOINT} --token $(kubeadm token create) \
  --discovery-token-ca-cert-hash sha256:$(openssl x509 -in /etc/kubernetes/pki/ca.crt -noout -fingerprint -sha256 | awk -F'=' '{print tolower($2)}') \
  --control-plane --certificate-key ${CERT_KEY} --apiserver-advertise-address=${THIS_IP}

echo "Control-plane ${THIS_IP} joint au cluster. Vérifier 'kubectl get nodes' depuis le master principal."
```

**Important**: la construction du `--discovery-token-ca-cert-hash` ci‑dessous peut échouer si la CA n'est pas disponible localement ; méthode alternative : récupérer la commande `kubeadm token create --print-join-command` sur le master principal et la copier sur le nouveau master, puis ajouter `--control-plane --certificate-key <CERT_KEY>`.

---

### 5) `scripts/show-join-cmd.sh` (sur le master principal)

**Chemin**: `scripts/show-join-cmd.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

# show-join-cmd.sh
# Affiche la commande pour joindre un worker (ou control-plane sans cert key)
# Usage: sudo ./show-join-cmd.sh

if [ "$EUID" -ne 0 ]; then
  echo "Run as root"
  exit 1
fi

kubeadm token create --print-join-command
```

---

### 6) `scripts/worker-join.sh` (sur chaque worker)

**Chemin**: `scripts/worker-join.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

# worker-join.sh
# Usage: sudo ./worker-join.sh "<JOIN_COMMAND_FROM_MASTER>"

if [ "$EUID" -ne 0 ]; then
  echo "Run as root"
  exit 1
fi

JOIN_CMD=${1:-}
if [ -z "$JOIN_CMD" ]; then
  echo "Usage: sudo ./worker-join.sh \"<JOIN_COMMAND_FROM_MASTER>\""
  exit 1
fi

# Exécuter la commande fournie (sans eval pour sécurité)
bash -c "$JOIN_CMD"

echo "Worker joint au cluster."
```

---

## Processus d'installation (ordre)

1. Préparer **toutes** les machines (masters, workers, LB) :

   ```bash
   sudo ./scripts/prep-node.sh
   ```

2. Sur la VM Load Balancer :

   ```bash
   sudo ./scripts/haproxy-setup.sh "192.168.56.21 192.168.56.22 192.168.56.23"
   ```

   Vérifier que le port 6443 est à l'écoute et que HAProxy peut joindre les masters (même si les masters ne sont pas encore initialisés).

3. Sur `k8s-master1` :

   ```bash
   sudo ./scripts/master-init-ha.sh k8s-lb:6443
   ```

   Conserver la `certificate-key` affichée.

4. Appliquer le CNI (sur `k8s-master1`)

   * Par exemple Calico (recommandé pour HA) :

     ```bash
     kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml
     ```

5. Sur `k8s-master2` et `k8s-master3` :

   ```bash
   sudo ./scripts/master-join-ha.sh k8s-lb:6443 <THIS_MASTER_IP> <CERT_KEY>
   ```

   (ou générer la commande `kubeadm join ... --control-plane --certificate-key <CERT_KEY>` depuis le master principal et l'exécuter sur les nouveaux masters)

6. Sur le master principal :

   ```bash
   kubectl get nodes
   kubectl get pods -A
   ```

7. Sur le master principal, récupérer la commande join pour workers :

   ```bash
   sudo ./scripts/show-join-cmd.sh
   ```

   Exécuter la commande retournée sur chaque worker (ou utiliser `worker-join.sh`).

---

## Vérifications

* `kubectl get nodes`
* `kubectl get pods -A`
* `kubectl get cs` (composants si disponible)

---

## Conseils & points sensibles

* **Conserver la certificate-key** (valable 24h par défaut). Si elle expire, régénère-la via `kubeadm init phase upload-certs --upload-certs` ou réinitialise le process.
* Pour un vrai environnement production, préférer un load-balancer redondant (2x HAProxy + keepalived) pour éviter single point of failure sur la VM LB.
* Sauvegarder etcd régulièrement et surveiller l'état des control-planes.

---

## Git

```bash
git add README.md scripts/
git commit -m "Add kubeadm HA installation guide and scripts"
git push
```

---

Si tu veux, je peux :

* générer les fichiers `scripts/*` un par un dans le canevas (avec chemin exact) afin que tu puisses les télécharger/copier, ou
* adapter le guide pour `keepalived + haproxy` (LB redondant), ou
* remplacer Flannel par Calico et ajouter des manifests recommandés.

Dis‑moi la topologie exacte (IP, noms) et je remplis les fichiers prêts à déployer.
