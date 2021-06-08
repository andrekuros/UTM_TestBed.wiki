#Container net Docekr Origin

https://hub.docker.com/r/containernet/containernet/

``docker pull containernet/containernet``


Run interactive container and directly start containernet example     

``$ docker run --name containernet -it --rm --privileged --pid='host' -v /var/run/docker.sock:/var/run/docker.sock containernet/containernet `` 
  
Run interactive container and drop to shell   
``$ docker run --name containernet -it --rm --privileged --pid='host' -v /var/run/docker.sock:/var/run/docker.sock containernet/containernet   /bin/bash``

Containetnet Docker did not work "off-the-shelf". To amke it work was necessary to install it in the docker base kernel.

`$ sudo apt-get install ansible git aptitude`  
`$ git clone https://github.com/containernet/containernet.git`  
`$ cd containernet/ansible`  
`$ sudo ansible-playbook -i "localhost," -c local install.yml`  



``docker run --name containernet -it --rm --privileged --pid='host' -p 14550:14550/udp -v d:/ShareCont:/containernet/examples -v /var/run/docker.sock:/var/run/docker.sock containernet/containernet   /bin/bash``


