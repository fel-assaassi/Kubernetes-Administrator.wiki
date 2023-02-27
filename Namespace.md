## Namespaces in the system
`kubectl get namespaces`

Or kubectl get ns

## How many pods exist in the research namespace?
`kubectl get pods --namespace=research`

## Create a pod in a namespace
`kubectl run redis --image=redis --namespace=finance or -n=finance`

## Create a namespace called dev-ns
`kubectl create namespace dev-ns`

## Which namespace has the blue pod in it?
`kubectl get pods --all-namespaces | grep blue`
OR
`kubectl get pods -A`

## What DNS name should the Blue application use to access the database db-service in its own namespace - marketing?
You can try it in the web application UI. Use port 6379.

Since the blue application and the db-service are in the same namespace, we can simply use the service name to access the database.

db-service

OR 

`kubectl get svc -n=marketing`
## What DNS name should the Blue application use to access the database db-service in the dev namespace?

db-service.dev.svc.cluster.local

## TIPS
### Test a command
If you simply want to test your command , use the --dry-run=client option
This will not create the resource, instead, tell you whether the resource can be created and if your command is right.

### -o yaml: This will output the resource definition in YAML format on screen.

### Generate a resource definition file quickly that you can then modify and create resources as required, instead of creating the files from scratch.
### Create an NGINX Pod
`kubectl run nginx --image=nginx`

### Generate POD Manifest YAML file (-o yaml). Don't create it(--dry-run)
`kubectl run nginx --image=nginx --dry-run=client -o yaml`

### Create a deployment
`kubectl create deployment --image=nginx nginx`

### Generate Deployment YAML file (-o yaml). Don't create it(--dry-run)
`kubectl create deployment --image=nginx nginx --dry-run=client -o yaml`

### Generate Deployment with 4 Replicas
kubectl create deployment nginx --image=nginx --replicas=4

### Scale a deployment using the kubectl scale command
kubectl scale deployment nginx --replicas=4

Another way to do this is to save the YAML definition to a file and modify
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > nginx-deployment.yaml

### Create a Service named redis-service of type ClusterIP to expose pod redis on port 6379
kubectl expose pod redis --port=6379 --name redis-service --dry-run=client -o yaml
(This will automatically use the pod's labels as selectors)

Or

kubectl create service clusterip redis --tcp=6379:6379 --dry-run=client -o yaml 
(This will not use the pods labels as selectors, instead it will assume selectors as app=redis. [You cannot pass in selectors as an option.](https://github.com/kubernetes/kubernetes/issues/46191) So it does not work very well if your pod has a different label set. So generate the file and modify the selectors before creating the service)


### Create a Service named nginx of type NodePort to expose pod nginx's port 80 on port 30080 on the nodes:
kubectl expose pod nginx --type=NodePort --port=80 --name=nginx-service --dry-run=client -o yaml
(This will automatically use the pod's labels as selectors, [but you cannot specify the node port](https://github.com/kubernetes/kubernetes/issues/25478). You have to generate a definition file and then add the node port in manually before creating the service with the pod.)

Or

kubectl create service nodeport nginx --tcp=80:80 --node-port=30080 --dry-run=client -o yaml

(This will not use the pods labels as selectors)

Both the above commands have their own challenges. While one of it cannot accept a selector the other cannot accept a node port. I would recommend going with the kubectl expose command. If you need to specify a node port, generate a definition file using the same command and manually input the nodeport before creating the service.