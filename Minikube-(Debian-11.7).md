```
sudo apt install -y curl

sudo apt install -y gnupg

sudo apt-get update && sudo apt-get install -y apt-transport-https
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubectl

sudo apt install -y docker.io

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube_latest_amd64.deb
sudo dpkg -i minikube_latest_amd64.deb

sudo usermod -aG docker $USER && newgrp docker

minikube start --vm-driver=docker
```

```
sudo apt install conntrack

VERSION="v1.26.0"
wget https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-$VERSION-linux-amd64.tar.gz
sudo tar zxvf crictl-$VERSION-linux-amd64.tar.gz -C /usr/local/bin
rm -f crictl-$VERSION-linux-amd64.tar.gz
```

Собрать cri-dockerd: [cri-dockerd.sh](https://github.com/kuzminem/home-server/blob/master/cri-dockerd.sh)

```
wget https://github.com/kuzminem/home-server/blob/master/cri-dockerd.sh
sudo ./cri-dockerd.sh
```
