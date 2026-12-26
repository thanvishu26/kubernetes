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

- kubectl rollout history deployment nginx  **(History of deployment)**

- kubectl delete deployment nginx	**(Delete deployment)**

- kubectl set image deployment/nginx-pod nginx=nginx:1.28 **(Update the image again)**

- kubectl expose deployment nginx --port=80 --target-port=80 --type=ClusterIP

  

**Deployment and ReplicaSet:**
When you create a Deployment, it automatically manages the ReplicaSet or ReplicationController for you. The primary role of the deployment is to manage the strategy for how updates are performed.

- **ReplicaSet:** Ensures that a specific number of replicas (pods) are running at any given time.

- **Deployment:** Manages the rolling update or recreate strategy during changes.



**YAML Script for Rolling Update Strategy**

Here’s a sample YAML script for a Deployment with a rolling update strategy. It ensures that only a specified number of pods are unavailable and a certain number of new pods are started during the update.

<img width="437" height="483" alt="image" src="https://github.com/user-attachments/assets/9421f46b-d576-4b0d-b6c1-9d77adc34cb7" />

**In this script:**

The RollingUpdateStrategy ensures that one new pod is created (maxSurge: 1) and one old pod is deleted (maxUnavailable: 1) during the update.

The deployment will run 3 replicas of nginx:1.16.

<img width="1400" height="93" alt="image" src="https://github.com/user-attachments/assets/ffdcc254-e134-44f7-a21d-b43812e96da0" />

                                     Created Rolling Update Strategy Deployment

<img width="1400" height="286" alt="image" src="https://github.com/user-attachments/assets/eb2e2336-fe18-47bc-a58e-7873f69b9f1a" />

                                     Deployment and Pods created using Rolling Update Strategy Deployment


**YAML Script for Recreate Strategy**

In scenarios where you need to ensure that all old pods are terminated before new ones start, you can use the Recreate strategy.

<img width="360" height="404" alt="image" src="https://github.com/user-attachments/assets/be2256b0-5938-407e-82e3-7b555e1cdb87" />

In this script:

The Recreate strategy will delete all existing pods before creating new ones, ensuring that no old pods are running during the update.

The deployment still maintains 3 replicas of the nginx:1.16 image, but they will all be terminated and then recreated during the update.

<img width="1366" height="100" alt="image" src="https://github.com/user-attachments/assets/5d9d9503-a1d8-46d4-a176-28be2e78a0d7" />

                                    Created Recreate Strategy Deployment

<img width="1400" height="299" alt="image" src="https://github.com/user-attachments/assets/b10e07a0-4fba-4d41-9846-1b3be3d927c9" />

                                    Deployment and Pods created using Recreate Strategy Deployment


**Scaling Deployments**

Kubernetes allows you to scale a deployment by adjusting the number of replicas.

- Scaling Up (Scale Out): Increases the number of running pod replicas to handle more traffic.

- Scaling Down (Scale In): Reduces the number of replicas when fewer resources are needed.

You can scale a deployment with the following command:

           kubectl scale deployment <DEPLOYMENT_NAME> --replicas=<NUM_REPLICAS>
                                    





