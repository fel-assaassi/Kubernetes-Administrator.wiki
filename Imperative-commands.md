## **Deploy** a pod named nginx-pod using the nginx:alpine image
`kubectl **run** nginx-pod --image=nginx:alpine`


## Deploy a redis pod using the redis:alpine image with the labels set to tier=db
`kubectl run redis --image=redis:alpine --dry-run=client -o yaml > redis-pod.yaml`

vi redis-pod.yaml 

`kubectl create -f redis-pod.yaml`

OR 

`kubectl run redis -l tier=db --image=redis:alpine`

## Create a pod called httpd using the image httpd:alpine in the default namespace. Next, create a service of type ClusterIP by the same name (httpd). The target port for the service should be 80.
`kubectl run httpd --image=httpd:alpine --port=80 --expose=true`

Expose Obligatory !!

If true, create a ClusterIP service associated with the pod.  Requires `--port`.





