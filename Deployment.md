## Get deployment
`kubectl get deployment`

OR

`kubectl get deploy`

## Check the image used to create the pods in a deployment
kubectl describe deploy frontend-deployment

## Create a new deployment called redis-deploy in the dev-ns namespace with the redis image. It should have 2 replicas
`kubectl create deployment redis-deploy --namespace=dev-ns --image=redis --replicas=2`

## Fix 
```yaml
---
apiVersion: apps/v1
kind: deployment
metadata:
  name: deployment-1
spec:
  replicas: 2
  selector:
    matchLabels:
      name: busybox-pod
  template:
    metadata:
      labels:
        name: busybox-pod
    spec:
      containers:
      - name: busybox-container
        image: busybox888
        command:
        - sh
        - "-c"
        - echo Hello Kubernetes! && sleep 3600
```

The value for kind is incorrect. It should be Deployment with a capital D.

## Create a deployment based on yaml file
`kubectl create deployment httpd-frontend --image=httpd:2.d-alpine --replicas=3`

`kubectl get deploy`

## Create a deployment
`kubectl create deployment --image=nginx nginx`

## Generate Deployment YAML file (-o yaml). Don't create it(--dry-run)
`kubectl create deployment --image=nginx nginx --dry-run=client -o yaml`

## Generate Deployment YAML file (-o yaml). Don't create it(--dry-run) with 4 Replicas (--replicas=4)
`kubectl create deployment --image=nginx nginx --dry-run=client -o yaml > nginx-deployment.yaml`

## Save it to a file, make necessary changes to the file (for example, adding more replicas) and then create the deployment.
`kubectl create -f nginx-deployment.yaml`

OR

## In k8s version 1.19+, we can specify the --replicas option to create a deployment with 4 replicas.
`kubectl create deployment --image=nginx nginx --replicas=4 --dry-run=client -o yaml > nginx-deployment.yaml`



