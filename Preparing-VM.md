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
Get-NetAdapter
New-NetIPAddress -IPAddress 192.168.0.1 -PrefixLength 24 -InterfaceIndex 66
Get-VMSwitch
Get-NetIPAddress -InterfaceAlias "vEthernet (default switch)"
Remove-NetIPAddress -InterfaceAlias "vEthernet (default switch)" -IPAddress 172.20.48.1
# Restart
Disable-NetAdapter -Name 'vEthernet (Default Switch)' -PassThru -Confirm:$false

##Melhor não mexer nisso por enquanto, usando Novo "External" de certo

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

## UMBRA
https://github.com/hyperledger-labs/umbra

``` 
sudo apt install git make
git clone https://github.com/hyperledger-labs/umbra
cd umbra
sudo make install

make install-fabric

``` 






