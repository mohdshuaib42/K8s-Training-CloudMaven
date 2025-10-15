## Day 2 Task of Kubernetes.
# Building docker images after creating Dockerfiles and HTML content for nginx, using minikube build.
```
docker build -t nginx1:lab1 ./dockerfiles/nginx1
docker build -t nginx2:lab1 ./dockerfiles/nginx2
docker build -t nginx3:lab1 ./dockerfiles/nginx3
```
![alt text](<Screenshots/Screenshot (224).png>)

# Dockerfile like this:
```
FROM nginx:stable-alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```
# HTML content and Pod name varies in h1 tag.
```
<!doctype html>
<html>
  <head><title>nginx1</title></head>
  <body><h1>Pod1 - port 80</h1></body>
</html>
```
# This is our deployment file
![alt text](<Screenshots/Screenshot (225).png>)
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx1-deploy
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx1
  template:
    metadata:
      labels:
        app: nginx1
    spec:
      containers:
      - name: nginx1
        image: nginx1:lab1           
        ports:
        - containerPort: 80
```
and applied the deployment.yaml 
```
kubectl apply -f deployment.yaml
```
# Then checked deployments and pods 
![alt text](<Screenshots/Screenshot (227).png>)
using 
``` 
kubectl get deployments
kubectl get pods -o wide
```
# After port forwarding accessed the page.
![alt text](<Screenshots/Screenshot (229).png>)
Like this
```
kubectl port-forward deploy/nginx1-deploy 8081:80

```

# Pod 1 at Port number: 8081
![alt text](<Screenshots/Screenshot (230).png>)

# Pod 2 at Port number: 8082
![alt text](<Screenshots/Screenshot (231).png>)

# Pod 3 at Port number: 8083
![alt text](<Screenshots/Screenshot (232).png>)




