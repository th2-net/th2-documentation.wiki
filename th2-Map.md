th2 toolkit is designed as a set of microservices that is build out of a number of repositories. On this page you can find the high level summary of the main components, including current [th2 dependencies](https://github.com/th2-net/th2-documentation/wiki/th2-dependencies/_edit#th2-dependencies). More information regarding th2 architecture and configuration details can be found in the corresponding README.md files in [each repository](https://github.com/th2-net).

## th2 INFRASTRUCTURE BOXES:
* [`/th2-infra`](https://github.com/th2-net/th2-infra) - consists of charts and its values for the deployment of infrastructure components. The repository is common for everyone, but you can fork or clone it if you need to customize values;
* [`/th2-infra-mgr`](https://github.com/th2-net/th2-infra-mgr) - Kubernetes operator responsible for rolling out schemas (`th2-infra-schema` - configuration of a test environment based on the [Kubernetes CRs](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)) from git repository to kubernetes. It monitors git repository and deploys changed components to your [namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/);
* [`/th2-infra-operator`](https://github.com/th2-net/th2-infra-operator) - java implementation of Kubernetes [custom resource controller](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/#custom-controllers) for th2 custom components. Monitors custom resources uploaded by `th2-infra-mgr` and uses CRs to configure message/event routing in RabbitMQ or uploads helm release for further configuration and deployment of th2 boxes;
* [`/th2-infra-schema`](https://github.com/th2-net/th2-infra-schema-demo) - configuration for th2 environment (that we call `infra-schema`);
* [`/th2-infra-editor`](https://github.com/th2-net/th2-infra-editor) - GUI for infrastructure management.

## th2 CORE BOXES:
* [`/th2-mstore`](https://github.com/th2-net/th2-mstore) - th2 box saves raw messages from [MQ pin](https://github.com/th2-net/th2-documentation/wiki/infra:-Theory-of-Pins-and-Links) into the data lake. It uses a store-common library.
* [`/th2-estore`](https://github.com/th2-net/th2-estore) - th2 box saves test events from [MQ pin](https://github.com/th2-net/th2-documentation/wiki/infra:-Theory-of-Pins-and-Links) into the data lake. It uses a store-common library.
* [`/th2-rpt-data-provider`](https://github.com/th2-net/th2-rpt-data-provider) - th2 box interacts with the data lake to retrieve events and messages by user requests.
* [`/th2-rpt-viewer`](https://github.com/th2-net/th2-rpt-viewer) - web based UI for th2 Reports, consists of events and messages provided by the `rpt-data-provider`.

## th2 BUILDING BLOCKS:
* [`/th2-conn`](https://github.com/th2-net/th2-conn) 
* [`/th2-codec`](https://github.com/th2-net/th2-codec-generic) 

## th2 CUSTOM COMPONENTS:
* [`/th2-act-template-j`](https://github.com/th2-net/th2-act-template-j) - active component with a set of functions implemented for the particular business logic. th2-act interacts with the other components through th2-codec, and sends messages to e.g. th2-conn or th2-hand. 
* [`/th2-sim`](https://github.com/th2-net/th2-sim)
* [`/th2-check2-recon`](https://github.com/th2-net/th2-check2-recon-template)
* [`/th2-read`](https://github.com/th2-net/th2-read-file-common-core)
* [`/th2-hand`](https://github.com/th2-net/th2-hand)

## SUMMARY TABLE:

 Name | Type | # per cluster | # per namespace |
|-----|------|---------|-------------|
| `/th2-infra` | infra | single | single |
| `/th2-infra-mgr` | infra | single | single |
| `/th2-infra-operator` | infra | single | single |
| `/th2-infra-schema` | infra | multiple | single |
| `/th2-infra-editor` | infra | multiple | single |
| `/th2-estore` | core | multiple | single |
| `/th2-mstore` | core | multiple | single |
| `/th2-rpt-data-provider` | core | multiple | single |
| `/th2-rpt-viewer` | core | multiple | single |

## th2 DEPENDENCIES
th2 dependencies are shown on the picture below:
![](https://github.com/th2-net/th2-documentation/blob/master/images/th2architecture/th2_dependencies.png)