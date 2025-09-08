# Web Server Deployment with Docker & Kubernetes

This project demonstrates deploying a simple static web server on Ubuntu using **Docker** and **Kubernetes**. It covers creating a web page, containerizing it, pushing to Docker Hub, and running it on a Kubernetes cluster.

---

## Project Structure
```

app/           -> index.html (static webpage)
docker/        -> Dockerfile
k8s/           -> deployment.yaml & service.yaml
README.md      -> Project documentation

````

---

## Steps

**1. Create Web App:**  
`app/index.html`:
```html
<h1>Hello from Docker + Kubernetes!</h1>
````

**2. Dockerize:**
`docker/Dockerfile`:

```dockerfile
FROM nginx:alpine
COPY ../app/index.html /usr/share/nginx/html/index.html
```

Build & test:

```bash
docker build -t mywebserver:1.0 docker/
docker run -d -p 8080:80 mywebserver:1.0
```

Push to Docker Hub:

```bash
docker tag mywebserver:1.0 <username>/mywebserver:1.0
docker push <username>/mywebserver:1.0
```

**3. Kubernetes Setup:**
Start Minikube:

```bash
minikube start --driver=docker
kubectl get nodes
```

**4. Kubernetes Deployment & Service:**
`k8s/deployment.yaml` deploys 2 replicas of the container.
`k8s/service.yaml` exposes it via NodePort (30007).

Deploy:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods
kubectl get svc
```

Access the app:

```bash
minikube service webserver-service
```

**5. Cleanup:**

```bash
kubectl delete -f k8s/service.yaml
kubectl delete -f k8s/deployment.yaml
minikube stop
```

---

## Conclusion

This project shows how to containerize an app with Docker, push it to Docker Hub, deploy it on Kubernetes, expose it externally, and clean up resources. It demonstrates practical DevOps skills for cloud-native application deployment.

```

---


