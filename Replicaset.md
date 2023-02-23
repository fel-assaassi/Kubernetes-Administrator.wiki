# **Kubernetes-Administrator wiki! :)**

# Get replicasets
kubectl get rs

# Describe a pod
kubectl describe pod new-replica-set

# Delete a specific pod
kubectl delete pod podname

# Find the version to use in resource files for rs (yaml)
kubectl explain replicaset

# Create a resource with a yaml file
kubectl create -f yaml_file
OR
kubectl apply -d yaml_file

# Correct the yaml file
```yaml
{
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
}
```

## Delete ReplicaSets

kubectl delete pods rs1 rs2 rs3 rs4 ( for many)

kubectl delete replicaset <replicaset-name>
Or
kubectl delete -f <file-name>.yaml

## To change an image in replicaset
kubectl edit rs rs_name.
In containers, edit the name of image.
Delete all the pods ( If it's always Failed )

## Scale replicaset to 5 PODs
kubectl scale rs new-replica-set --replicas=5
or kubectl edit replicaset & change it manually

## To see all the created objects at once
kubectl get all

## Create an NGINX Pod
kubectl run nginx --image=nginx

## Generate POD Manifest YAML file (-o yaml). Don't create it(--dry-run)
kubectl run nginx --image=nginx --dry-run=client -o yaml

## Create a deployment
kubectl create deployment --image=nginx nginx

## Generate Deployment YAML file (-o yaml). Don't create it(--dry-run)
kubectl create deployment --image=nginx nginx --dry-run=client -o yaml

## Generate Deployment YAML file (-o yaml). Don't create it(--dry-run) with 4 Replicas (--replicas=4)
kubectl create deployment --image=nginx nginx --dry-run=client -o yaml > nginx-deployment.yaml

## Save it to a file, make necessary changes to the file (for example, adding more replicas) and then create the deployment.
kubectl create -f nginx-deployment.yaml

OR

## In k8s version 1.19+, we can specify the --replicas option to create a deployment with 4 replicas.
kubectl create deployment --image=nginx nginx --replicas=4 --dry-run=client -o yaml > nginx-deployment.yaml
