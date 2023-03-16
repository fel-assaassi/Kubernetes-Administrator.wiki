it is the Kubernetes scheduler that decides which node a pod goes to. The scheduler takes into consideration the amount of resources required by a pod and those available on the nodes.

If there is no sufficient resources available on any of the nodes, Kubernetes holds back scheduling the pod.
You will see the pod in a pending state. If you look at the events, you will see the reason, insufficient CPU.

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

# Node Affinity vs Taints and Tolerations

We apply a taint to the nodes marking them with their colors, blue, red and green, and we then set a toleration on the pods to tolerate the respective colors. However, taints and tolerations does not guarantee that the pods will only prefer these nodes.

With node affinity, we first label the nodes with their respective colors, blue, red, and green. We then set node selectors on the pods to tie the pods to the nodes. However, that does not guarantee that other pods are not placed on these nodes. In this case, there is a chance that one of the other pods may end up on our nodes.

As such, a combination of taints, and tolerations, and node affinity rules can be used together to completely dedicate nodes for specific pods.

We first use taints and tolerations to prevent other pods from being placed on our nodes, and then we use node affinity to prevent our pods from being placed on their nodes.

# Resource Requests
By default, Kubernetes assumes that a pod or a container within a pod requires 0.5 CPU and 256 mebibyte of memory.
This is known as the resource request for a container.

Now, if you know that your application will need more than this, you can modify these values by specifying them in your pod or deployment definition files.

0.5 = 500 m (milli); 0.1 = 100 m (**1m is the minimum value of CPU**)
256 Mi, 1G (Gigabyte), 1Gi(Gibibyte)
```
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp-color
  labels:
    name: simple-webapp-color
spec:
 containers:
 - name: simple-webapp-color
   image: simple-webapp-color
   ports:
    - containerPort:  8080
   resources:
     requests:
      memory: "1Gi"
      cpu: "1"
```

**Note: Remember Requests and Limits for resources are set per container in the pod.**

## Exceed Limits
A container cannot use more CPU resources than its limit. In case of CPU, Kubernetes throttles the CPU so that it does not go beyond the specified limit.

So if a pod tries to consume more memory than its limit constantly, the pod will be terminated.
```
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp-color
  labels:
    name: simple-webapp-color
spec:
 containers:
 - name: simple-webapp-color
   image: simple-webapp-color
   ports:
    - containerPort:  8080
   resources:
     requests:
      memory: "1Gi"
      cpu: "1"
     limits:
       memory: "2Gi"
       cpu: "2"
```

## Default resource requitements and limits

CPU default namespace
```
apiVersion: v1
kind: LimitRange
metadata:
  name: cpu-limit-range
spec:
  limits:
  - default:
      cpu: 1
    defaultRequest:
      cpu: 0.5
    type: Container
```

Memory default namespace

```
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-limit-range
spec:
  limits:
  - default:
      memory: 512Mi
    defaultRequest:
      memory: 256Mi
    type: Container
```

## A pod called rabbit is deployed. Identify the CPU requirements set on the Pod
`kubectl describe pod rabbit` ( inspect requests )

## OOMKilled status
The status OOMKilled indicates that it is failing because the pod ran out of memory. Identify the memory limit set on the POD.

## The elephant pod runs a process that consumes 15Mi of memory. Increase the limit of the elephant pod to 20Mi. 
Delete and recreate the pod if required. Do not modify anything other than the required fields.

`kubectl delete pods elephant`

`kubectl create -f /tmp/kubectl-edit-2855823117.yaml`

or

`kubectl replace --force -f /tmp/kubectl-edit-2855823117.yaml`

```    
resources:
      limits:
        memory: 20Mi
```   
**Not this**
```   
spec:
  containers:
  - args:
    - --vm
    - "1"
    - --vm-bytes
    - 15M
    - --vm-hang
    - "1"
```

# Deamon Sets
DaemonSets are like ReplicaSets, as in it helps you deploy multiple instances of pods. But it runs one copy of your pod on each node in your cluster.

Whenever a new node is added to the cluster, a replica of the pod is automatically added to that node. And when a node is removed the pod is automatically removed.

The DaemonSet ensures that one copy of the pod is always present in all nodes in the cluster.

The kube-proxy component can be deployed as a DaemonSet in the cluster.
