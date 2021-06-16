Step 1: Create a new sudo user

```
sudo adduser fabric
sudo usermod -aG sudo fabric
su fabric
```
Step 2: cURL

```
sudo apt-get update sudo apt-get install curl curl --version
sudo usermod -aG docker fabric
```

Step 3: Golang
```
//curl -O https://storage.googleapis.com/golang/go1.11.linux-amd64.tar.gz
//tar xvf go1.11.linux-amd64.tar.gz
sudo apt-get install golang
//export GOPATH=$HOME/go export PATH=$PATH:$GOPATH/bin
```

Step 4: Nodejs and npm

```
//curl -sL https://deb.nodesource.com/setup_8.x -o nodesource_setup.sh
//sudo bash nodesource_setup.sh
sudo apt-get install nodejs
```

Step 5: Python 2.7

```
sudo apt-get install python
```

Step 6: Install Samples, Binaries and Docker Images

```
curl -sSL http://bit.ly/2ysbOFE | bash -s
```

Step 7: Test the Umbra fabric network

```

python3 fabric/local-2orgs.py
sudo nano /tmp/umbra/source/umbra/broker/operator.pyD

umbra-cli --uuid umbra-cli --address 127.0.0.1:9988 --debug --source /tmp/umbra/fabric/
```
# Inside Umbra-cli

```
load /tmp/umbra/fabric/local-2orgs.json
install
start
begin
end
stop
```

# Begin error Solution
``sudo nano /usr/local/lib/python3.8/dist-packages/umbra-nspkg.pth``
