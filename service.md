**Understanding Kubernetes Services: ClusterIP and NodePort**

In Kubernetes, services are crucial for ensuring stable networking between pods, and for enabling external access to your applications. They provide a way to expose an application running on a set of pods as a network service, and they handle traffic routing, load balancing, and automatic service discovery.

A Kubernetes Service is used to expose a group of Pods through a stable IP address and DNS name.

Pods can be recreated with new IP addresses. A Service provides a consistent way to access them.

**Creating Services in Kubernetes**

A service in Kubernetes is used to expose a set of pods and make them available to either internal or external clients. Services act as a load balancer, distributing incoming traffic to the pods.

Here is an example of creating a NodePort and **ClusterIP service**:

**ClusterIP Service :**

The ClusterIP service is the default service type in Kubernetes. It makes the service accessible only within the Kubernetes cluster and is used for internal communication between services and pods.

**ClusterIP Service YAML Example:**

<img width="310" height="297" alt="image" src="https://github.com/user-attachments/assets/a2fbf4f7-0c2b-41fe-8b1b-9140156b7c47" />

In this example:

- The selector ensures that this service routes traffic to pods labeled with app: myapp.
  
- Port 80 is exposed by the service, which forwards traffic to port 8080 on the selected pods.

- The ClusterIP type exposes the service internally in the cluster.

   <img width="442" height="35" alt="image" src="https://github.com/user-attachments/assets/cfa576d0-6e0e-43ec-a4e8-ccc1fdc88010" />

                                                 Created Cluster IP Service

  <img width="618" height="64" alt="image" src="https://github.com/user-attachments/assets/6edf8712-667d-4b36-8e2e-1133f1e03754" />

                                                  List of Services

  






