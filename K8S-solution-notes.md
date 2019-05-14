# k8s运维工具
## kuberhealthy 
[kuberhealthy](https://github.com/Comcast/kuberhealthy)
Easy synthetic testing for Kubernetes clusters. Supplements other solutions like Prometheus nicely.

### What is Kuberhealthy?
Kuberhealthy performs synthetic tests from within Kubernetes clusters in order to catch issues that would otherwise go unnoticed. Instead of trying to identify all the things that could potentially go wrong, Kuberhealthy replicates real workflow and watches carefully for the expected Kubernetes behavior to occur. Kuberhealthy serves both a JSON status page and a Prometheus metrics endpoint for integration into your choice of alerting solution. More checks will be added in future versions to better cover service provisioning, DNS resolution, disk provisioning, and more.

Some examples of errors Kuberhealthy has detected in production:

* Nodes where new pods get stuck in Terminating due to CNI communication failures
* Nodes where new pods get stuck in ContainerCreating due to disk provisoning errors
* Nodes where new pods get stuck in Pending due to container runtime errors
* Nodes where Docker or Kubelet crashes or has restarted
* Nodes that are unable to properly communicate with the api server due to kube-api request limiting
* Nodes that cannot provision or terminate pods quickly enough due to high I/O wait
* A pod in the kube-system namespace that is restarting too quickly
* A Kubernetes component that is in a non-ready state
* Intermittent failures to access or create custom resources
* Kubernetes system services remaining technically "healthy" while their underlying pods are crashing too much
  * kube-scheduler
  * kube-apiserver
  * kube-dns