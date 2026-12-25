A Kubernetes Deployment is used to manage application Pods. It maintains the desired number of replicas, supports scaling, self-healing, rolling updates, and rollback. It helps ensure applications run reliably without manual Pod management.


<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/ee83e7eb-ab47-4041-81ff-e053098fe7f0" />

**Deployment Strategies:**
Deployment strategies determine how updates are applied to your application. Kubernetes supports two main deployment strategies:

**1. Recreate Strategy:**
This strategy first deletes all the existing pods before launching new ones.
It causes a brief downtime since no pods are running while the new ones are starting.
Example: When you want to ensure that no old versions of your application run during the update.

**2. Rolling Update Strategy (default):**
The Rolling Update strategy ensures that updates are applied gradually by launching new pods one by one and deleting older pods one by one, ensuring minimal downtime.
This method allows the application to remain available during the update process.

**Important responsibilities of Deployment**
1. **Pod management:** Maintains the required number of Pods.
2. **Scaling:** Increases or decreases the number of replicas.
3. **Self-healing:** Recreates Pods if they fail or get deleted.
4. **Rolling updates:** Updates applications without taking everything down at once.
5. **Rollback:** Allows you to return to a previous application version.
   
**Useful commands**
**Command	Purpose**

- kubectl get deployments	**(List deployments)**

- kubectl get pods	**(List pods)**

- kubectl describe deployment nginx	**(Deployment details)**

- kubectl scale deployment nginx --replicas=5	**(Scale to 5 Pods)**

- kubectl rollout status deployment nginx	**(Check deployment status)**

- kubectl rollout undo deployment nginx	**(Rollback deployment)**

- kubectl delete deployment nginx	**(Delete deployment)**

**Deployment and ReplicaSet:**
When you create a Deployment, it automatically manages the ReplicaSet or ReplicationController for you. The primary role of the deployment is to manage the strategy for how updates are performed.

- **ReplicaSet:** Ensures that a specific number of replicas (pods) are running at any given time.

- **Deployment:** Manages the rolling update or recreate strategy during changes.



**YAML Script for Rolling Update Strategy**

Here’s a sample YAML script for a Deployment with a rolling update strategy. It ensures that only a specified number of pods are unavailable and a certain number of new pods are started during the update.

**apiVersion: apps/v1**

**kind: Deployment**

**metadata:**

  **name: my-app-deployment**

**spec:**

  **replicas: 3**
 
  **strategy:**
  
    **type: RollingUpdate**
   
    **rollingUpdate:**
   
     ** maxSurge: 1**
      
    **  maxUnavailable: 1**
  
 ** selector:**
 
   ** matchLabels:**
   
      **app: my-app**
  
  **template:**
  
   ** metadata:**
    
     ** labels:**
      
      **  app: my-app**
    
   ** spec:**
    
     ** containers:**
      
     ** - name: my-app-container**
      
       ** image: nginx:1.16****
