http://kubernetes.io/docs/user-guide/kubectl-cheatsheet/

Kube Controller
```
kubectl create -f <file.yaml> --record
kubectl get deployments
kubectl get replicationcontroller
kubectl get pods
```

Work with nodes
```
kubectl get nodes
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
kubectl exec PODNAME -it -- sh
kubectl exec PODNAME -- COMMAND
kubectl logs -f PODNAME
```

Work with deployment
```
kubectl get deployments --show-labels
kubectl get deployments -l key=value
kubectl get deployment DEPLOYMENTNAME
kubectl get deployments
kubectl describe deployment DEPLOYMENTNAME
kubectl delete deployment DEPLOYMENTNAME
kubectl apply -f <file.yaml>
kubectl edit deployments DEPLOYMENTNAME
kubectl scale --replicas=<number> -f <file.yaml>
```

Work with service
```
kubectl get services --show-labels
kubectl get services -l key=value
kubectl get service SERVICENAME
kubectl describe service SERVICENAME
kubectl delete service SERVICENAME
kubectl edit service SERVICENAME
```

Work with exec pod
```
kubectl exec -it PODNAME sh|bash|ash