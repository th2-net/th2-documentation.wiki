# Kubernetes installation  
At every node of your cluster you must install:
* containerd.io
* kubelet
* kubectl
* kubeadm

***

### Run the following commands sequentially
1. Add repositories  

    ```
    sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    ```

    ```
    cat <<EOF | tee /etc/yum.repos.d/kubernetes.repo
    [kubernetes]
    name=Kubernetes
    baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
    enabled=1
    gpgcheck=1
    repo_gpgcheck=1
    gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
    exclude=kubelet kubeadm kubectl
    EOF
    ```

2. Install packages  
**NOTE:** please change versions according to what you would like to use ([compatibility table](https://github.com/th2-net/th2-documentation/wiki/Software-compatibility-matrix))

    ```
    yum install -y iproute-tc containerd.io kubelet-1.21.13 kubeadm-1.21.13 kubectl-1.21.13 --disableexcludes=kubernetes
    ```

3. Disable swap  

    ```
    sudo swapoff -a
    ```
    Note: swap should be disabled in /etc/fstab (comment it out)

4. Set SELinux in permissive mode (effectively disabling it)
    ```
    sudo setenforce 0
    sudo sed -i 's/^SELINUX=enforcing$/SELINUX=disabled/' /etc/selinux/config
    ```

5. Disable firewall 
    ```
    sudo systemctl disable firewalld && systemctl stop firewalld
    ```

    <details>
    <summary>or you can add rules</summary>  

    ```
    # Master
    firewall-cmd --permanent --add-port=6443/tcp # Kubernetes API server
    firewall-cmd --permanent --add-port=2379-2380/tcp # etcd server client API
    firewall-cmd --permanent --add-port=10250/tcp # Kubelet API
    firewall-cmd --permanent --add-port=10251/tcp # kube-scheduler
    firewall-cmd --permanent --add-port=10252/tcp # kube-controller-manager
    firewall-cmd --permanent --add-port=8285/udp # Flannel
    firewall-cmd --permanent --add-port=8472/udp # Flannel
    firewall-cmd --add-masquerade --permanent
    firewall-cmd --permanent --add-port=30000-32767/tcp # if NodePort on master is required
    firewall-cmd --reload
    systemctl restart firewalld
    
    # Worker
    firewall-cmd --permanent --add-port=10250/tcp
    firewall-cmd --permanent --add-port=8285/udp # Flannel
    firewall-cmd --permanent --add-port=8472/udp # Flannel
    firewall-cmd --permanent --add-port=30000-32767/tcp # NodePort range
    firewall-cmd --add-masquerade --permanent
    firewall-cmd --reload
    systemctl restart firewalld
    ```

    </details>

6. Enable services  

    ```
    systemctl enable containerd; systemctl enable kubelet
    ```

7. Run the following command to set up the kernel modules immediately

    ```
    sudo modprobe overlay && modprobe br_netfilter
    ```

8. Install kernel modules for containerd

    ```
    sudo tee /etc/modules-load.d/containerd.conf<<EOF
    overlay
    br_netfilter
    EOF
    ```

9. Set system level settings for Kubernetes networking works as expected 

    ```
    sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
    net.bridge.bridge-nf-call-ip6tables = 1
    net.bridge.bridge-nf-call-iptables = 1
    net.ipv4.ip_forward = 1
    EOF
    ```

10. To take effect immediately run
    
    ```
    sysctl --system && echo 1 > /proc/sys/net/ipv4/ip_forward
    ```

11. Containerd settings

    ```
    containerd config default > /etc/containerd/config.tomlsystemctl
    start containerd
    ```
***
### **_Reminder: all steps above(1-11) must be performed at every node that you would like to use in your Kubernetes cluster_**
***

# Cluster creation
12. Init your cluster

    ```
    kubeadm init --pod-network-cidr=10.244.0.0/16
    ```




