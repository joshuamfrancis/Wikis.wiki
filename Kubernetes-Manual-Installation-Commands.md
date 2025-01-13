# Digital Ocean Droplet Creation
Create VM
    OS: Ubuntu 24.10 x64
    Basic plan, Regular CPU, select the smallest 2 CPU option.
    Set password authentication.

# Kubernetes Installation Process

## Install Kubernetes on Master Node

### 1. Upgrade apt packages
```bash
sudo apt-get update
```

2. Create a configuration file for containerd:
```bash
cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF
```

3. Load modules:
```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

4. Set system configurations for Kubernetes networking:
```bash
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
```
5. Apply new settings:
```bash
sudo sysctl --system
```

6. Install containerd:
```bash
sudo apt-get update && sudo apt-get install -y containerd
```

7. Create a default configuration file for containerd:
```bash
sudo mkdir -p /etc/containerd
```

8. Generate default containerd configuration and save to the newly created default file:
```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
```

9. Restart containerd to ensure new configuration file usage:
```bash
sudo systemctl restart containerd
```

10. Verify that containerd is running.
```bash
sudo systemctl status containerd
```

11. Disable swap:
```bash
sudo swapoff -a
```

12. Disable swap on startup in /etc/fstab:
```bash
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

13. Install dependency packages:
```bash
sudo apt-get update && sudo apt-get install -y apt-transport-https curl gpg
```

14. Download and add GPG key:
# curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

15. Add Kubernetes to repository list:
# cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
# deb https://apt.kubernetes.io/ kubernetes-xenial main
#EOF
```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

16. Update package listings:
```bash
sudo apt-get update
```
17. Install Kubernetes packages (Note: **If you get a dpkg lock message, just wait a minute or two before trying the command again**):
# sudo apt-get install -y kubelet=1.24.0-00 kubeadm=1.24.0-00 kubectl=1.24.0-00
```bash
sudo apt-get install -y kubelet kubeadm kubectl
```

18. Turn off automatic updates:
```bash
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

**Log into both Worker Nodes to perform previous steps 1 to 18.**

19. Initialize the Cluster-

20. Initialize the Kubernetes cluster on the control plane node using kubeadm (Note: This is only performed on the Control Plane Node):
```bash
sudo kubeadm init --pod-network-cidr 192.168.0.0/16 --kubernetes-version 1.32.0
```

21. Set kubectl access:
```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

22. Test access to cluster:
```bash
kubectl get nodes
```

23. **Install the Calico Network Add-On -**

24. On the Control Plane Node, install Calico Networking:
```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.24.5/manifests/tigera-operator.yaml
```
```bash 
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.24.5/manifests/custom-resources.yaml
```

25. Wait for 2-4 Min and Check the status of the control plane node:
```bash
kubectl get nodes
```

26. Join the Worker Nodes to the Cluster

a. In the Control Plane Node, create the token and copy the kubeadm join command (NOTE: The join command can also be found in the output from kubeadm init command):
```bash
kubeadm token create --print-join-command
```
b. In both Worker Nodes, paste the kubeadm join command to join the cluster. Use sudo to run it as root:
```bash
sudo kubeadm join ...
```
c. In the Control Plane Node, view cluster status (Note: You may have to wait a few moments to allow all nodes to become ready):
```bash
kubectl get nodes
```