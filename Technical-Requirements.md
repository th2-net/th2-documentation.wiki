Please follow the guidlines below when choosing hardware for your th2 solution:
* The rigth balance of CPUs, memory, disks, number of nodes depends on your particular use case, the number of services you are planing to deploy and the expected data load.
* Approximate configuartion options for a few use cases are available in the [Configuration Options](https://github.com/th2-net/th2-documentation/wiki/Technical-Requirements/_edit#configuration-options) section. The suggested hardware are the minimum required. You may need to increase CPU capacity, memory, and disk space beyond the recommended minimums.
* General recomendations for [Hardware](https://github.com/th2-net/th2-documentation/wiki/Technical-Requirements/_edit#hardware-requirements) and [Software](https://github.com/th2-net/th2-documentation/wiki/Technical-Requirements/_edit#software-requirements) are available in the particular sections.
* The recommended working disk capacity, CPU and memory required for th2 installation can be calculated via the following formula (please find the reference table below) :

  __**th2 env = Infra + Core + Monitoring + Building blocks + Custom + [Data Storage(Cassandra)](https://github.com/th2-net/th2-documentation/wiki/Technical-Requirements/_edit#apache-cassandra-cluster-hardware-requirements)**__ , where:


| Infra & Core Components | Memory (MB) | CPU (millicores) | Comment |
|-----|------|---------|-------------|
| th2 infra | 1000 MB | 800 m | Required for all solutions: helm, infra-mgr, infra-editor, infra-operator |
| th2 core | 2500 MB | 2000 m | Required for all solutions: mstore, estore, rpt-provider, rpt-viewer |
| th2 monitoring | 1500 MB | 2000 m | Recommended. Plus Loki log storage: 150 GB disk space|
| Rabbitmq replica 1 in th2 infra | 2000 MB | 1000 m |Required for all solutions  |
| Other supporting components in th2 infra | 500 MB | 250 m | Depends on the deployment configuration. E.g. in-cluster CD system, ingress and etc |

| Custom & Building blocks components | Memory (MB) | CPU (millicores) | Comment |
|-----|------|---------|-------------|
| th2 in-cluster connectivity services | 200 MB * n | 200 m * n | Depends on number of connectivity instances. 1 Connectivity service * n e.g. if we have 10 connectivity instances: 200 MB * 10 = 2000 MB|
| th2 codec, act | 200 MB * n | 200 m * n |  |
| th2 check1 |  |  |  |
| th2 Java read  | 200 MB * n | 200 m * n |  |
| th2 recon | 200 MB * n | 200 m * n | cacheSize = (podMemoryLimit - 70MB) / (AvrRawMsgSize * 10 * (SUM(number of group in rule))) |
| th2 check2 | 800 MB * n  | 200 m * n |  |
| th2 hand | 300 MB * n | 400 m * n |  |


## Apache Cassandra cluster hardware requirements
   Though it is possible to use Cassandra single-node installation, generally it’s recommended to setup at least 3-nodes cluster. Requirements to each node are the same.
   
 | Apache Cassandra node | Memory (MB) | CPU (Сores) | Disk space (GB) |
 |-----|------|---------|-------------|
 | Cassandra node_n | 8000 MB | 4 | / 15 GB<br/>/var 200 GB |


***

## Configuration options:

**Note:** You may want to mount /var filesystem to disk partition or LVM of required size during node creation. This approach is very convenient because considerable amount of disk space which demanded by Cassandra, docker or other container runtime is allocated inside /var filesystem by default.

<details>
<summary> ###Use case #1. Single machine cluster for PoC or development </summary>

Kubernetes node:
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 6-8 CPU cores | 16-32 GB RAM | /var 150 GB<br/>/opt 150 GB |
</details>

<details>
<summary>**Use case #2. Single machine cluster with moderate amount of workloads (less than 100 pods), without NFT testing**</summary>

Kubernetes cluster resources
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 8-12 CPU cores | 32 GB RAM | /var 80 GB<br/>/opt 150 GB (for logs and metrics)|

Cassandra cluster, 3 nodes, each:
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 4 CPU cores | 8 GB RAM |/var 500 GB |
</details>

<details>
<summary>**Use case #3. Cluster with significant amount of workloads (more than 100 pods) with NFT testing**</summary>

Kubernetes master node:
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
|2-4 CPU cores | 2-4 GB RAM |/ 20 GB|

Kubernetes 3 or more worker nodes, each:
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 8-12 cpu cores | 32 GB RAM |/ 80 GB |

Logs and metrics storage:
150 GB disk space

Cassandra cluster, 3 nodes, each:
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 4 CPU cores | 8 GB RAM |/ 1 TB |
</details>

## Software requirements:
### th2 node
[Kubernetes - before you begin](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/#before-you-begin)

* Container runtime __Docker CE__  (version 19+ or 20+)
installed with the following parameters in /etc/docker/daemon.json
```
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m" 
  },
  "storage-driver": "overlay2"
}
```
* [__Overlay2 storage driver prerequisites__](https://docs.docker.com/storage/storagedriver/overlayfs-driver/#prerequisites)
* __Kubernetes__ (version 1.19.x-1.21.x latest patch version)
  Kubernetes cluster installed (single master node as development mode, master and 2+ workers as production mode) with the [flannel CNI plugin](https://coreos.com/flannel/docs/latest/kubernetes.html#the-flannel-cni-plugin) . [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
    
  Flannel CNI installation:
  ```
  kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
  ```

### Operator Box
* __git__
* __kubectl__ (Kubernetes command-line tool)
* __Helm 3+__ utility for th2 components deployment into kubernetes
* __Chrome 75__ or newer 

### Developer box
* __Access to Maven/PyPI repositories (public and private)__
* __git 2+__
* __IDE (IntelliJ IDEA CE)__
* __OpenJDK 11__
* __Gradle distribution (installed or available by http url for Gradle Wrapper)__
* __Python 3.8+__
* __Chrome 75 or newer__

### Apache Cassandra node
* __Cassandra 3.11.6__
* __Python 3.7+ (for cqlsh)__
* __JAVA 8__

### Binary artifacts box
* Nexus Repository OSS or similar

### Source code repository box
* Gitlab CE or similar

***

## Hardware requirements:
* Machines that meet kubeadm’s minimum requirements for the workers
* One or more machines running one of:
    * Ubuntu 16.04+
    * Debian 9+
    * CentOS 7
    * Red Hat Enterprise Linux (RHEL) 7
    * Fedora 25+

* Unique hostname, MAC address, and product_uuid for every node.
* Certain ports are open on your machines. https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#check-required-ports
* Cassandra ports: By default, Cassandra uses 7000 for cluster communication (7001 if SSL is enabled), 9042 for native protocol clients, and 7199 for JMX. The internode communication and native protocol ports are configurable in the Cassandra Configuration File. The JMX port is configurable in cassandra-env.sh (through JVM options). All ports are TCP.
* Swap disabled. You MUST disable swap in order for the kubelet to work properly.
* Full network connectivity between all machines in the cluster (public or private network)
* sudo privileges on all machines
* SSH access from one device to all nodes in the system
* Connectivity to repositories and registries:
> * kubernetes-dashboard: https://kubernetes.github.io/dashboard/
> * flux: https://charts.fluxcd.io
> * ingress-nginx: https://kubernetes.github.io/ingress-nginx
> * loki: https://grafana.github.io/loki/charts
> * stable: https://charts.helm.sh/stable
> * th2: https://th2-net.github.io
> * ghcr.io
> * quay.io
> * docker.io
> * k8s.gcr.io