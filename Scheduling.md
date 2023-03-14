## To see the schedulers
`kubectl get pods --namespace kube-system`

## Manually schedule a pod on node01
```
spec:
  nodeName: node01
```

## Schedule the same pod on the controlplane node.
kubectl replace --force -f nginx.yaml


```
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: controlplane
  containers:
  -  image: nginx
     name: nginx
```

# Labels and selectors
## We have deployed a number of PODs. They are labelled with tier, env and bu. How many PODs exist in the dev environment (env)?
`kubectl get pods --selector env=dev --no-headers | wc -l` (Find the pods using the selector; without header - wordcount -l)


## How many PODs are in the finance business unit (bu)?
`kubectl get pods --selector bu=finance --no-headers | wc -l`

## How many objects are in the prod environment including PODs, ReplicaSets and any other objects?
` kubectl get all --selector env=prod --no-headers | wc -l` (Not pods)

## Identify the POD which is part of the prod environment, the finance BU and of frontend tier?
kubectl get pods-l env=prod,bu=finance,tier=frontend
kubectl get all --selector env=prod,bu=finance,tier=frontend (no spaces between ,)

## A ReplicaSet definition file is given replicaset-definition-1.yaml. Try to create the replicaset. There is an issue with the file. Try to fix it.
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
   name: replicaset-1
spec:
   replicas: 2
   selector:
      matchLabels:
        tier: front-end
   template:
     metadata:
       labels:
        tier: front-end (change nginx)
     spec:
       containers:
       - name: nginx
         image: nginx
```
 
# Taints and Tolerations
`kubectl describe node node01 | grep taint`


## Create a taint on node01 with key of spray, value of mortein and effect of NoSchedule
`kubectl taint node node01 spray=mortein:NoSchedule`

## Create a new pod with the nginx image and pod name as mosquito.
`kubectl run mosquito --image=nginx`

```
apiVersion: v1
kind: Pod
metadata:
  name: mosquito
spec:
  containers:
  - image: nginx
    name: mosquito
```

## Create another pod named bee with the nginx image, which has a toleration set to the taint mortein.

`kubectl run bee --image=nginx --dry-run=client -o yaml > bee.yaml`

`cat bee.yaml`

`vi bee.yaml`
```
---
apiVersion: v1
kind: Pod
metadata:
  name: bee
spec:
  containers:
  - image: nginx
    name: bee
  tolerations:
  - key: spray
    value: mortein
    effect: NoSchedule
    operator: Equal
```

`kubectl create -f bee.yaml`

`kubectl get pods`

## 