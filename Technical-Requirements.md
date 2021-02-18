Сomponents calculations:  
__th2 env = Infra + Core + Building blocks + Custom + Cassandra *__<br>

| Base & Core Components | Memory (MB) | CPU (millicores) | Comment |
|-----|------|---------|-------------|
| th2 infra | 1000 MB | 800 m | helm, infra-mgr, infra-editor, infra-operator |
| th2 core | 2500 MB | 2000 m | mstore, estore, rpt-provider, rpt-viewer |
| Rabbitmq replica 1 | 2000 MB | 1000 m | need to test |
| Monitoring | 1500 MB | 2000 m | |
| Other supporting components | 500 MB | 250 m | e.g. in-cluster CD system, ingress and etc |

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
 | Cassandra node_n | 4000 MB | 2 | 15 GB for “/ “ mount + 200 GB for “/var“ mount |

## Configuration options:

### Single machine cluster for PoC or development
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 6-8 CPU cores | 16 GB RAM | 300 GB |

### Single machine cluster with moderate amount of workloads (less than 100 pods), without NFT testing
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 8-12 CPU cores | 32 GB RAM | 80 GB |

Additional disk space required:
Loki log storage 150 GB

Cassandra cluster, 3 nodes:
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 4 CPU cores | 6 GB RAM | 500 GB |

### Cluster with significant amount of workloads (more than 100 pods) with NFT testing

Kubernetes master node:
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
|2-4 CPU cores | 2-4 GB RAM |20 GB|

Kubernetes 3 or more worker nodes:
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 8-12 cpu cores | 32 GB RAM | 80 GB |

Loki log storage:
150 GB disk space

Cassandra cluster, 3 nodes:
| CPU (Сores) | Memory(MB) | Disk space (GB) |
|-|-|-|
| 4 CPU cores | 6 GB RAM | 1 TB |

## Software requirements:
### th2 node
[Kubernetes - before you begin](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/#before-you-begin)

* __Docker CE__  (version 19+)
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
* __Kubernetes__ (version 18)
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
* __git__
* __IDE__
* __Chrome 75__ or newer 

### Apache Cassandra node
* __Cassandra 3.11.6__
* __Python 3.7+__
* __JAVA 11__	

### Binary artifacts box
* Nexus Repository OSS or similar

### Source code repository box
* Gitlab CE or similar

## Hardware requirements:
* Machines that meet kubeadm’s minimum requirements for the workers
* One or more machines running one of:
    * Ubuntu 16.04+
    * Debian 9+
    * CentOS 7
    * Red Hat Enterprise Linux (RHEL) 7
    * Fedora 25+

* Full network connectivity between all machines in the cluster (public or private network is fine)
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