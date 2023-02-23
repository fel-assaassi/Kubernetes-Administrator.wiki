# Welcome to the Kubernetes-Administrator wiki!

# Get replicasets
kubectl get rs

# Describe a pod
kubectl describe pod new-replica-set

# Delete a specific pod
kubectl delete pod podname

# Find the version to use in resource files (yaml)
kubectl explain replicaset | grep VERSION

# Create a resource with a yaml file
kubectl create -f /root/replicaset-definition-1.yaml

# Correct the yaml file
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-2
spec:
  replicas: 2
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: nginx
    spec:
      containers:
      - name: nginx
        image: nginx

// Solution

apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-2
spec:
  replicas: 2
  selector:
    matchLabels:
      tier: nginx
  template:
    metadata:
      labels:
        tier: nginx
    spec:
      containers:
      - name: nginx
        image: nginx