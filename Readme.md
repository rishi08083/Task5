# 🚀 TASK 5: Build a Kubernetes Cluster Locally with Minikube

### 👨‍💻 Author: Rishi Shori

---

## 🎯 Objective

To deploy and manage an application inside a local Kubernetes cluster using **Minikube**, **kubectl**, and **Docker**.

This task helps understand Kubernetes fundamentals — including deployments, services, scaling, and pod management.

---

## 🧰 Tools Used

- 🐳 **Docker Desktop**
- ☸️ **Minikube**
- 🔧 **kubectl**
- 🧑‍💻 **PowerShell / Terminal**

---

## ⚙️ Step 1: Install Minikube & kubectl

### Using Chocolatey (Windows)

```bash
choco install minikube kubernetes-cli
```

### Check Versions

```bash
minikube version
kubectl version --client
```

---

## 🟢 Step 2: Start the Minikube Cluster

Start the cluster using the Docker driver:

```bash
minikube start --driver=docker --memory=3000 --cpus=2
```

After successful setup, verify the cluster:

```bash
minikube status
kubectl get nodes
```

### Expected Output:

```
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

---

## 🧱 Step 3: Create Deployment

### File: `deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: my-app-container
          image: nginx:latest
          ports:
            - containerPort: 80
```

### Apply Deployment:

```bash
kubectl apply -f deployment.yaml
```

### Check Running Pods:

```bash
kubectl get pods
```

---

## 🌐 Step 4: Expose the Application via Service

### File: `service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30007
```

### Apply Service:

```bash
kubectl apply -f service.yaml
```

### Check Services:

```bash
kubectl get services
```

### Access App in Browser:

```bash
minikube service my-app-service
```

---

## 📈 Step 5: Scale the Deployment

Scale replicas (e.g., from 2 → 4):

```bash
kubectl scale deployment my-app --replicas=4
```

### Verify Pods:

```bash
kubectl get pods
```

---

## 🔍 Step 6: Inspect and Debug

### Describe a Pod:

```bash
kubectl describe pod <pod-name>
```

### View Logs:

```bash
kubectl logs <pod-name>
```

### Access Minikube Dashboard (Optional):

```bash
minikube dashboard
```

## 🧠 Outcome

By completing this task, you will:

- ✅ Understand Kubernetes core components
- ✅ Learn how to deploy, expose, and scale apps in K8s
- ✅ Use kubectl effectively for managing pods and services
- ✅ Run a fully functional local Kubernetes environment with Minikube

---

## 🏁 Conclusion

This task successfully demonstrates how to:

1. Set up a Kubernetes cluster locally using Minikube
2. Deploy and expose an application with YAML manifests
3. Scale and manage the application using kubectl

---

## 🪄 Commands Summary

| Action                | Command                                                 |
| --------------------- | ------------------------------------------------------- |
| **Start Minikube**    | `minikube start --driver=docker --memory=3000 --cpus=2` |
| **View Cluster**      | `kubectl get nodes`                                     |
| **Create Deployment** | `kubectl apply -f deployment.yaml`                      |
| **Create Service**    | `kubectl apply -f service.yaml`                         |
| **Scale Pods**        | `kubectl scale deployment my-app --replicas=4`          |
| **Check Logs**        | `kubectl logs <pod-name>`                               |
| **Open App**          | `minikube service my-app-service`                       |
| **Stop Minikube**     | `minikube stop`                                         |
| **Delete Cluster**    | `minikube delete`                                       |

---

## 📝 Additional Tips

- **Check Minikube IP:** `minikube ip`
- **SSH into Minikube:** `minikube ssh`
- **View All Resources:** `kubectl get all`
- **Delete Resources:** `kubectl delete -f deployment.yaml`

---

## 🔗 Useful Resources

- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
