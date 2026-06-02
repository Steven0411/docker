# Microservices, Containers and Docker

## Virtualisation vs Containerisation

* Virtualisation:
  * Allows you to create virtual, simulated environments from a single physical machine.
  * Benefits:
    * Many virtual servers can be place onto one physical server allowing for better hardware utilization.
    * Better hardware utilization can mean saving on additional resources
    * Because they're seperated from the rest of the system they won't interfere with whats running on the host hardware
    * Can test applications on different environments by just creating different virtual environments instead of needing to use different physical machines
    * Eliminate the need for dedicated testing hardware
    * Provide additional disaster recovery options

* Containterisation:
  * Allows software to be packaged in a container thats shares the host OS and can be moved ad run in any environment
  * A container runs on the same kernel as the host OS but allows for isolation from the host OS without the overhead of running a full vm.
  * Benefits:
    * Portability - containers bundle dependencies so can be run in any environment
    * Efficiency - containers use all available resources and minimize overhead
    * Agility - containers can be quickly developed used and then shut down until needed again - called orchestration
    * Compartmentalizing - containers can be used to break down large aplications into smaller more manageable sections allowing for developers to more easily make changes to the code
    * Security - containers are isolated from each other if one is compromised all the others remain secure even those on the same host
    * Fast - containers allow for fast startup of apps since the speed of the app is unaffected by any overhead

## Microservices

### What are they?

* An architecture where an application is divided into small, independent services that communicate over a network instead of one monolithic application.

### How are they made possible?

* An application is built as independent components that run each application process as a service.
* These services communivcate using lightweight API's

### Benefits

* Scalability - Because the components are all independent new components can be introduced without any downtime
* Fault isolation - If one component has an error it doesn't cause issues with the rest of the system
* Productivity - Smaller services allow for smaller more focused teams that don't need to worry about the complexity of the entire system
* Fast deployment - A change/update to one service doesn't require redeployment of the whole application since each service deploys independently
* Cost-efficient - Optimizing resource allocation since teams work on small services reduces development and maintenance costs

## Docker

### What is it?

* Open source
* Used for developing, shipping and running applications
* Allows you to manage infrastructure in the same way you manage applications
* Containerisation platform

### Alternatives

* Podman
* containerd and nerdctl
* LXC
* runc
* Rancher Desktop
* Kubernetes
* Red Hat OpenShift
* Hyper-V Containers

### How it works

* Docker uses a dockerfile and docker Images to build containers
* A dockerfile is a textfile with the instructions for building your source code
  * The dockerfile is essentially the instructions to build the image.
* A docker Image is a standalone executable file used to create a container for your application
  * Essentially the blueprint to create an environment in which your application can be run
* These two work together to provide portable and efficient ways to package application and their dependencies

### Success story using Docker

* Ataccama
  * Problem - Outdated infrastructure needed updated for business cloud agility, scalability, and security with modern AI requirements.
  * Solution - Update monolithic infrastructure to containerized approach with Docker Business. 
* The Warehouse Group
  * Problem - Long setup times, inconsistent environments, and slow deployment cycles.
  * Solution - Streamline dev environments by transitioning from VMs to Docker containers. 
* ZEISS
  * Problem - Need for consistent and efficient AI model deployment across multiple platforms.
  * Solution - Adoption of Docker Business for seamless AI model and code deployment. 

* Stories from: https://www.docker.com/customer-stories/#ataccama