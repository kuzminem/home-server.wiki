## Ставим Debian.

### Установка Minikube.

```
sudo apt install gnupg

sudo apt install curl

sudo apt install apt-transport-https

curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list
sudo apt install kubectl
```

* `curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube_latest_amd64.deb`
* `sudo dpkg -i minikube_latest_amd64.deb`

* [crictl](https://github.com/kubernetes-sigs/cri-tools)
