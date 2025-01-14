crass@minikube:~/.kube$ kubectl config get-clusters
NAME
k8s-cluster1
minikube


kubectl config get-users

crass@minikube:~/.kube$ kubectl config delete-context k8s-cluster1
deleted context k8s-cluster1 from /home/crass/.kube/config

удаляем

kubectl config delete-context k8s-cluster1

kubectl config delete-cluster k8s-cluster1