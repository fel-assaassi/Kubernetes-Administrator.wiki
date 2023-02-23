# List services
kubectl get services

# The type of the default kubernetes service
Cluster IP

# The targetPort configured on the kubernetes service
kubectl describe service & check TargetPort = 6443

#  Endpoints are attached on the kubernetes service
kubectl describe service & check endpoints

# Example of yaml file service to access the web application simple-webapp
```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  type: NodePort
  ports: 8080
    - targetPort:
      port: 8080
      nodePort: 30080
  selector:
    name: simple-webapp
```


