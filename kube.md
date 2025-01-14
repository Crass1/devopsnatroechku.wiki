После этих шагов, containerd будет использовать драйвер systemd для управления cgroup, что соответствует настройкам kubeadm по умолчанию для Kubernetes 1.22 и позже.
Дополнительную информацию по настройке драйвера cgroup для containerd и kubeadm можно найти в официальной документации Kubernetes:




sudo kubeadm init \
  --apiserver-advertise-address=192.168.77.21 \
  --pod-network-cidr 10.244.0.0/16
  
  
  
  
  
To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.77.21:6443 --token fa2mbi.4uudytf3jcb7o1yo \
        --discovery-token-ca-cert-hash sha256:f1da151a33c6c8ec3066d53a027d6f2469f8acf9ce7d258ec797ec622e2e5770




kubectl get po -A
kubectl get po -A -o wide


kubeadm token list     Живет 23 часа
kubeadm token generate


# add worker nodes
# kubeadm token generate
# kubeadm token create <generated-token> --print-join-command --ttl=0
sudo kubeadm join 10.128.0.28:6443 --token zvxm7y.z61zq4rzaq3rtipk \
        --discovery-token-ca-cert-hash sha256:9b650e50a7a5b6261746684d033a7d6483ea5b84db8932cb70563b35f91080f7
		
		
kubectl get ns

augit log

изоляция для безопасности