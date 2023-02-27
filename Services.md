# List services
kubectl get services

# The type of the default kubernetes service
Cluster IP

# The targetPort configured on the kubernetes service
kubectl describe service & check TargetPort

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
# Expose application within the cluster on port 6379
Create a service redis-service to expose the redis application within the cluster on port 6379.

`kubectl expose pod redis --port=6379 --name=redis-service`
