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

