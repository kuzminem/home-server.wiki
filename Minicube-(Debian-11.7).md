```
sudo apt install docker.io

sudo apt install gnupg

sudo apt install curl

sudo apt install apt-transport-https

sudo apt install conntrack

VERSION="v1.26.0"
wget https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-$VERSION-linux-amd64.tar.gz
sudo tar zxvf crictl-$VERSION-linux-amd64.tar.gz -C /usr/local/bin
rm -f crictl-$VERSION-linux-amd64.tar.gz

curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list
sudo apt install kubectl

curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
chmod +x minikube
sudo mkdir -p /usr/local/bin/
sudo install minikube /usr/local/bin/
```

Собрать cri-dockerd: [cri-dockerd.sh](https://github.com/kuzminem/home-server/blob/master/cri-dockerd.sh)

```
wget https://github.com/kuzminem/home-server/blob/master/cri-dockerd.sh
sudo ./cri-dockerd.sh
```

`minikube start --vm-driver=docker`
