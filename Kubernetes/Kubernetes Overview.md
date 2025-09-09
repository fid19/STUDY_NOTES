Kubernetes - a powerful open-source container orchestration platform developed by Google. With docker, we can encapsulate each component to it's own container, bundled with all the necessary virtual machine and host OS.
The reason why containers are more efficient is because they share the host's OS kernel rather than carry separate OS images.


>[!NOTE]
>Docker's goal is not to virtualize different operating systems like hypervisors do; instead, it focuses on containerizing and deploying applications with consistent behavior across environments.


**Docker-based architecture, the flow is**

Hardware -> OS -> Docker -> Containers (with their own libraires and dependencies)


### Container Orchestration




**Containers** - are isolated environments that run their own processes and services, manage mounts and have a dedicated  networking interfaces. 

**Nodes** - A node is a physical or virtual machine where kubernetes is installed.

**Cluster** - Sets of nodes grouped together

**Master** - Watches over the node in the cluster and responsible for the actual orchestration of containers on the worker node.

### Components 
- API Server - acts as the front end for kubernetes, handling commands from users and management interfaces.

- **etcd** Key-Value Store - A distributed reliable store for all cluster data.

- **Scheduler** -  Assigns containers to nodes based on resource availability.

- **Controller** - The  brain behind orchestration. They're responsible for noticing and responding when nodes, container goes down.

- **Kubelet** - The agent runs on each node to make sure the container are running as expected.

- **Container Runtime** - Underlying runtime used to run container.


**kubectl**

The kubectl CLI tool is for managing Kubernetes cluster. The tool allows you to deploy, manage and troubleshoot applications running on Kubernetes. With kubectl, you can retrieve detailed cluster information, monitor node status and manage workloads.

```shell

# Run/deploy an application on the cluster
kubectl run hello

# View information about a cluster-info
kubectl cluster-info

# Get all the nodes on the cluster
kubectl get nodes

```


The Container Runtime Interface (CRI) K8s enables the kubelet (an agent) to communicate with various container runtimes like containerd

**CLI - crictl**
- crictl provides a CLI for CRI-compatible container runtimes
- Installed separately
- Used to Inspect and debug container runtimes
- 

**CLI - nerdctl**

- nerdctl provides a Docker-like CLI for containerd
- nerdctl supports Docker compose
- nerdctl supports newest features in containerd
	- Encrypted container images

![[frame_640.jpg]]

![[frame_650.jpg]]

