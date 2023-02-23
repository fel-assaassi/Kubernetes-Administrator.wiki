## Namespaces in the system
kubectl get namespaces

## How many pods exist in the research namespace?
kubectl get pods --namespace=research

## Create a pod in a namespace
kubectl run redis --image=redis --namespace=finance

