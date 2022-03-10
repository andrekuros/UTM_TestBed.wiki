## Commands
```
sudo apt-get update
sudo apt-get upgrade (problens with nvidia graphics)
sudo apt-get install net-tools
sudo apt install samba
```

## Using SSH  
   
#### Activate on Linux
```
sudo apt-get install openssh-server  
sudo service ssh status
sudo nano /etc/ssh/sshd_config
sudo service ssh restart
```
#### Access:
`` ssh usuario@ip-alvo ``

### Adjusting Windows NAT adapter

```
Ref:
[https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/user-guide/setup-nat-network](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/user-guide/setup-nat-network)

## Share Folder

sudo apt install samba
Share can be done directly in the interface (if in use)


## Install docker

ref: https://docs.docker.com/engine/install/ubuntu/
```
sudo apt-get remove docker docker-engine docker.io containerd runc
--
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
--
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
--
sudo apt-get install docker-ce docker-ce-cli containerd.io

``` 

### Portainer

Very useful interface to see conatiners accessed //[ip]:9000

```
docker volume create portainer_data
```
```
docker run -d -p 8000:8000 -p 9443:9443 --name portainer \
    --restart=always \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer_data:/data \
    portainer/portainer-ce:2.11.1
```   

## UMBRA
https://github.com/hyperledger-labs/umbra

``` 
sudo apt install git make
git clone https://github.com/hyperledger-labs/umbra
cd umbra
sudo make install

make install-fabric

``` 






