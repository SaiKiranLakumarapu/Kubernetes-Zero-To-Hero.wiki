 **Kubernetes Architecture Image:**                         
![Kubernetes-architecture](https://github.com/SaiKiranLakumarapu/Kubernetes-Zero-To-Hero/assets/51695055/11fadb79-b1e9-4b10-9c1a-9c5bdb0c9c41)
           

There are two nodes. They are **Master Node/Control Plane** and **Worker Node/Data Plane**. There can be more than one worker node in Kubernetes cluster.

**Components in Worker Node are:**

**1) Container Runtime.**

**2) Kubelet.**

**3) Kube-proxy.**


**POD**: Pod is the smallest unit in the Kubernetes cluster.

**1) Container Runtime**: This is used to run the container that is available in the pod.

**2) Kubelet:** This is used to monitor the pod, which is the smallest unit in the kubernetes cluster. It helps to run the pods. It monitors the state of the pod, whether it is running or not. If suppose a pod is not running in the worker node, it informs the maim component in the Master Node and the component name is **API Server**.

**3) Kube-proxy:** It provides networking capabilities. It provides IP address for pods. It provides load balancing capabilities. It uses IP tables from Linux machines, for networking related purpose.

_**Worker Node has all components to run a pod/applications, then why Master Node?**_

_**Reason:**_ For any enterprise tools, like to decide in which node the pod should be created, etc.. some other enterprise level activities.

**Components in Master Node:**

**1) API Server.**

**2) Scheduler.**

**3) etcd.**

**4) Controller Manager.**

**5) Cloud Controller Manager.**


**1) API Server:** This exposes the Kubernetes to the external world. It takes the request from the external world. If suppose a user needs to create a pod, then he needs to contact API Server which in turn checks and decides which nide is free and on which node should the pod be created. This API Server just decides where the pod needs to be created and action is taken by another component that is available in Master Node.

**2) Scheduler:** It takes request or instructions from the API Server regarding pod creation and then creates pod or resources on the node specified by the API Server.

**3) etcd:** It acts a backup service. It acts as backing server of entire cluster. It stores entire Kubernetes cluster information in form of objects or key-value pair. This stored information of Kubernetes cluster can be used to restore cluster in case any changes made to cluster or if cluster is deleted.

**4) Controller Manager:** It controls the different kinds of controllers available in Kubernetes cluster, like replica set, etc.. This controller manager ensures all controller in Kubernetes cluster are running.

**5) Cloud Controller Manager(CCM).** To create a service or feature like storage or load balancer on specific cloud provider, by Kubernetes, then CCM helps. CCM is open source utility( open source GitHub repo). This being a open source, specific cloud operator writes a logic for that cloud operator, so that Kubernetes will use this logic to work as per required.








