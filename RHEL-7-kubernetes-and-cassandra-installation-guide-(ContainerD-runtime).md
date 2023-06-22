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

4. Enable services  

    ```
    systemctl enable containerd; systemctl enable kubelet
    ```

5. Run the following command to set up the kernel modules immediately

    ```
    sudo modprobe overlay && modprobe br_netfilter
    ```

6. Install kernel modules for containerd

    ```
    sudo tee /etc/modules-load.d/containerd.conf<<EOF
    overlay
    br_netfilter
    EOF
    ```

7. Set system level settings for Kubernetes networking works as expected 

    ```
    sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
    net.bridge.bridge-nf-call-ip6tables = 1
    net.bridge.bridge-nf-call-iptables = 1
    net.ipv4.ip_forward = 1
    EOF
    ```

8. To take effect immediately run
    
    ```
    sysctl --system && echo 1 > /proc/sys/net/ipv4/ip_forward
    ```

9. Containerd settings

    ```
    containerd config default > /etc/containerd/config.tomlsystemctl
    start containerd
    ```
***
### **_Reminder: all steps above(1-9) must be performed at every node that you would like to use in your Kubernetes cluster_**
***

# Cluster creation
10. 



