# The tools that one should always know and carry when working with Kubernetes

[Velero - Backup and DR tool](https://velero.io/)
[Sonobuoy - Diagnostic tool](https://sonobuoy.io/)

# Turnkey Kubernetes Applications (Commercial)
[containership for multi-cloud](https://containership.io/containership-platform)

# Kubernetes self-hosting
* kops - good choice for the AWS cloud and it is production ready tool for self managed K8S
* Kubespray - production grade tool for on-premise and bare-metal machines
* TK8 - a command line tool using terraform and kubespray. TK8 not only builds a Kubernetes cluster, but will also install optional add-ons for you, including Jmeter Cluster for load testing, Prometheus for monitoring, Jaeger, Linkerd or Zipkin for tracing, Ambassador API Gateway with Envoy for ingress and load balancing, Istio for service mesh support, Jenkins-X for CI/CD, and Helm or Kedge for packaging on Kubernetes.

# Support K8S production guide and material
[K8S the hard way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
* kubeadm - good for setup and installation on bare metal or any cloud
* tarmak - can repair and upgrade node in place
* rancher kubernetes engine (rke) - supports HA control plane
* puppet kubernetes modue - installs and configures k8s on existing nodes to support HA control plane and etcd
* kubeformation - online k8s configurator provides cloud provider's automation API. It is good for those using Deployment Manager on GCP


# Recommendations for Buy or Build
the common sense principles is to use the philosophy of run less software.
It is based on 3 pillars
> 1. Choose Standard Technology
> 1. Outsource undifferentiated heavy lifting
> 1. Create enduring competitive advantage

