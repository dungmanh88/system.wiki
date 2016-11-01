Kube Controller
```
kubectl create -f <file.yaml> --record
kubectl get deployments
kubectl get replicationcontroller
kubectl get pods
```


Work with pods
```
kubectl get pods --show-labels
kubectl get pods -l key=value
kubectl get pod PODNAME
kubectl get pod PODNAME -o wide
kubectl get pods
kubectl delete pod PODNAME
kubectl describe pod PODNAME
```