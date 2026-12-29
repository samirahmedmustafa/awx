# Install Docker and deploy AWX on kind

This guide installs Docker from its static binaries, creates a local Kubernetes cluster with kind, and deploys AWX using the AWX Operator.

> **Note:** Docker, kind, and AWX run on the host. Ensure it has enough CPU, memory, and disk space for the cluster.

## 1. Install Docker

Set the Docker version and download the static binaries:

```bash
VER=29.10.2
curl -fsSLO "https://download.docker.com/linux/static/stable/x86_64/docker-${VER}.tgz"
tar xzf "docker-${VER}.tgz"
sudo install -m 755 docker/* /usr/bin/
```

Verify the installed versions:

```bash
docker --version
dockerd --version
```

Create the Docker group if it does not already exist, and prepare Docker's data directory:

```bash
getent group docker >/dev/null || sudo groupadd --system docker
sudo mkdir -p /product/kind/data /etc/docker
```

Configure Docker:

```bash
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "data-root": "/product/kind/data",
  "group": "docker",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2"
}
EOF
```

Create the systemd socket unit:

```bash
sudo tee /etc/systemd/system/docker.socket >/dev/null <<'EOF'
[Unit]
Description=Docker Socket for the API

[Socket]
ListenStream=/run/docker.sock
SocketMode=0660
SocketUser=root
SocketGroup=docker

[Install]
WantedBy=sockets.target
EOF
```

Create the containerd service unit:

```bash
sudo mkdir -p /product/containerd/data /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i -E 's|^root[[:space:]]*=.*$|root = "/product/containerd/data"|' /etc/containerd/config.toml
grep -n '^root[[:space:]]*=' /etc/containerd/config.toml
```

```bash
sudo tee /etc/systemd/system/containerd.service >/dev/null <<'EOF'
[Unit]
Description=containerd container runtime
After=network.target local-fs.target

[Service]
ExecStartPre=-/sbin/modprobe overlay
ExecStart=/usr/bin/containerd
Type=notify
Delegate=yes
KillMode=process
Restart=always
RestartSec=5
LimitNPROC=infinity
LimitCORE=infinity
LimitNOFILE=infinity
TasksMax=infinity
OOMScoreAdjust=-999

[Install]
WantedBy=multi-user.target
EOF
```

Create the Docker service unit:

```bash
sudo tee /etc/systemd/system/docker.service >/dev/null <<'EOF'
[Unit]
Description=Docker Application Container Engine
After=network-online.target docker.socket containerd.service
Wants=network-online.target containerd.service
Requires=docker.socket

[Service]
Type=notify
ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
ExecReload=/bin/kill -s HUP $MAINPID
TimeoutStartSec=0
RestartSec=2
Restart=always
LimitNPROC=infinity
LimitCORE=infinity
LimitNOFILE=infinity
TasksMax=infinity
Delegate=yes
KillMode=process
OOMScoreAdjust=-500

[Install]
WantedBy=multi-user.target
EOF
```

Reload systemd and start Docker and containerd:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now containerd docker.socket docker.service
sudo systemctl status docker --no-pager
```

Optionally add your user to the Docker group to run Docker commands without `sudo`. Log out and back in for the group change to take effect.

```bash
sudo usermod -aG docker "$USER"
```

## 2. Create a kind cluster

Install kind v0.33.0:

```bash
curl -fsSLO https://github.com/kubernetes-sigs/kind/releases/download/v0.33.0/kind-linux-amd64
chmod +x kind-linux-amd64
sudo mv kind-linux-amd64 /usr/bin/kind
```

Clone the AWX Operator repository and check out version 2.19.1:

```bash
git clone https://github.com/ansible/awx-operator.git
cd awx-operator
git checkout tags/2.19.1
```

Create the kind cluster configuration:

```bash
cat > kind.config <<'EOF'
apiVersion: kind.x-k8s.io/v1alpha4
kind: Cluster
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 32000
        hostPort: 32000
        listenAddress: "0.0.0.0"
        protocol: tcp
  - role: worker
EOF
```

Create the cluster:

```bash
kind create cluster --config=kind.config
```

Optionally install the ingress-nginx controller:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

Set the current Kubernetes context's default namespace to `awx`:

```bash
kubectl config set-context --current --namespace=awx
```

## 3. Deploy the AWX Operator

Create `kustomization.yaml` in the `awx-operator` directory:

```bash
cat > kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - github.com/ansible/awx-operator/config/default?ref=2.19.1

images:
  - name: quay.io/ansible/awx-operator
    newTag: 2.19.1
  - name: gcr.io/kubebuilder/kube-rbac-proxy
    newName: quay.io/brancz/kube-rbac-proxy
    newTag: v0.15.0

namespace: awx
EOF
```

Apply the operator configuration:

```bash
kubectl apply -k .
```

## 4. Create the AWX instance

Create the AWX custom resource:

```bash
cat > awx-cr.yaml <<'EOF'
---
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx-demo
spec:
  service_type: nodeport
  nodeport_port: 32000
  extra_settings:
    - setting: CSRF_TRUSTED_ORIGINS
      value:
        - "http://100.83.87.84:32000"
EOF
```

Create the AWX instance:

```bash
kubectl create -f awx-cr.yaml
```

AWX deployment can take several minutes. Watch the pods until they are ready:

```bash
kubectl get pods -n awx -w
```

When the deployment is ready, open [http://localhost:32000/](http://localhost:32000/).

The default username is `admin`. Retrieve the generated password with:

```bash
kubectl get secret awx-demo-admin-password \
  -n awx \
  -o jsonpath='{.data.password}' | base64 --decode
echo
```

(Optional): to change password
```bash
kubectl exec -it -n awx deployment/awx-demo-web   -c awx-demo-web -- awx-manage changepassword admin
```

(Optional): Sync the password to the secret awx-demo-admin-password, so other admins can fetch it
```bash
read -rsp "Current AWX admin password: " AWX_PASSWORD
printf '\n'
printf '%s' "$AWX_PASSWORD" |
  kubectl create secret generic awx-demo-admin-password -n awx \
    --from-file=password=/dev/stdin --dry-run=client -o yaml |
  kubectl apply -f -
unset AWX_PASSWORD
```

## 5. Delete the cluster

To remove the kind cluster and its resources:

```bash
kind delete cluster
```
