
ref: https://www.linuxtips.io/post/descomplicando-o-kubernetes-01


INSTALANDO O KUBECTL

LINUX

# curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl

# chmod +x kubectl && mv kubectl /usr/local/bin/


MACOS

# curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/darwin/amd64/kubectl

# chmod +x kubectl && mv kubectl /usr/local/bin/

No MacOS, você pode também realizar a instalação através do brew:

# brew install kubectl


WINDOWS

# curl -Lo https://storage.googleapis.com/kubernetes-release/release/v1.9.0/bin/windows/amd64/kubectl.exe

Se você utiliza o PSGallery:

# Install-Script -Name install-kubectl -Scope CurrentUser -Force    

install-kubectl.ps1 [-DownloadLocation <path>]

doc:

https://kubernetes.io/docs/tasks/tools/install-minikube/



INSTALANDO O MINIKUBE

LINUX

#curl -Lo minikube https://github.com/kubernetes/minikube/releases/download/v0.28.0/minikube-linux-amd64

# chmod +x minikube && mv minikube /usr/local/bin/


MACOS

# curl -Lo minikube https://github.com/kubernetes/minikube/releases/download/v0.28.0/minikube-darwin-amd64

# chmod +x minikube && mv minikube /usr/local/bin/


WINDOWS

https://github.com/kubernetes/minikube/releases/download/v0.25.0/minikube-windows-amd64

Com isso, já podemos iniciar o nosso minikube e seus componentes:



INICIANDO O MINIKUBE

# minikube start

Starting local Kubernetes v1.10.0 cluster...

Starting VM...

Downloading Minikube ISO

153.08 MB / 153.08 MB [============================================] 100.00% 0s

Getting VM IP address...

Moving files into cluster...

Downloading kubeadm v1.10.0

Downloading kubelet v1.10.0

Finished Downloading kubelet v1.10.0

Finished Downloading kubeadm v1.10.0

Setting up certs...

Connecting to cluster...

Setting up kubeconfig...

Starting cluster components...

Kubectl is now configured to use the cluster.

Loading cached images from config file.



Para visualizar todos o node do minikube

# kubectl get nodes

NAME       STATUS    ROLES     AGE       VERSION

minikube   Ready     master    1m        v1.10.0


Nesse caso somente temos um, afinal estamos rodando o minikube justamente por esse motivo, para roda-lo quando temos somente uma máquina. Lembre-se, ele é recomendado somente para estudos, nunca em produção.



# Instalar Virtual Box
https://www.virtualbox.org/wiki/Downloads