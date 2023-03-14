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

## Get node information of a pod
`kubectl get pods -o wide`

## Remove a taint of node
`kubectl taint node controlplane node-role.kubernetes.io/master:NoSchedule-node/controlplane untainted`


## Which nodes can the pods for the blue deployment be placed on?
We need to check taints on both nodes

`kubectl describe node node01 | grep Taints`

No taint on both nodes

# Node Selectors

To limit this pod to run on the larger node, we add a new property called node selector to the spec section and specify the size as large.

## Label node
`kubectl label nodes <node-name> <label-key>=<label-value>`

`kubectl label nodes node-1 size=Large`

## To create a pod definition
```
apiVersion: v1
kind: Pod
metadata:
 name: myapp-pod
spec:
 containers:
 - name: data-processor
   image: data-processor
 nodeSelector:
  size: Large
```

# Node Affinity
```
apiVersion: v1
kind: Pod
metadata:
 name: myapp-pod
spec:
 containers:
 - name: data-processor
   image: data-processor
 affinity:
   nodeAffinity:
     requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: size
            operator: In (NotIn), (Exists = check if the label size exists on the nodes)
            values: 
            - Large
            - Medium
            - Small

```

## Node affinity Types

But what if node affinity could not match a node with a given expression?

* Available
> * requiredDuringScheduling**Ignored**DuringExecution
> * preferredDuringScheduling**Ignored**DuringExecution

During scheduling is the state where a pod does not exist and is created for the first time.

Say an administrator removed the lavel :
Pods will continue to run and any changes in node affinity will not impact them once they are scheduled. 

* Planned
> * requiredDuringScheduling**Required**DuringExecution
> * preferredDuringScheduling**Required**DuringExecution


## How many Labels exist on node node01?
`kubectl describe nodes node01`

## Apply a label color=blue to node node01
```
labels:
    beta.kubernetes.io/arch: amd64
    beta.kubernetes.io/os: linux
    kubernetes.io/arch: amd64
    kubernetes.io/hostname: node01
    kubernetes.io/os: linux
    color: blue
```

OR

`kubectl label node node01 color=blue`

## Set Node Affinity to the deployment to place the pods on node01 only.
Edit the deployment blue file & add Node Affinity
Search in documentation of kubernetes !!
```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      run: nginx
  template:
    metadata:
      labels:
        run: nginx
    spec:
      containers:
      - image: nginx
        imagePullPolicy: Always
        name: nginx
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: color
                operator: In
                values:
                - blue
```

## Which nodes are the pods placed on now
Describe all pods :

`kubectl describe pods | grep node`

OR

`kuebctl get pods -o wide`

## Create a new deployment named red with the nginx image and 2 replicas, and ensure it gets placed on the controlplane node only.
Use the label key - node-role.kubernetes.io/control-plane - which is already set on the controlplane node.

`kubectl create deployment red --image=nginx --replicas=2 --dry-run=client -o yaml > red.yaml`

`vi red.yaml`

`kubectl create -f red.yaml`

```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: red
spec:
  replicas: 2
  selector:
    matchLabels:
      run: nginx
  template:
    metadata:
      labels:
        run: nginx
    spec:
      containers:
      - image: nginx
        imagePullPolicy: Always
        name: nginx
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: node-role.kubernetes.io/control-plane
                operator: Exists
```
