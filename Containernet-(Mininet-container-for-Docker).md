# Container net Docekr Origin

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


# Solution to access files
 
 In VM share through interface ubuntu
 Samba need to chande minimal protocol (20.04)
 
# Run ContainerNet
 sudo docker run --name containernet -it --rm --privileged --pid='host' -v /home/kuros/share:/containernet/examples -v /var/run/docker.sock:/var/run/docker.sock containernet/containernet  /bin/bash
 
# Using Portainer.io
 
 ``  docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce  ``
 http://0.0.0.0:9000
 
# Using px4 SITL - Exporting port
 
 docker run --rm -it jonasvautherin/px4-gazebo-headless 192.168.0.3
 
 To run direct in the Docker "ContainerNEt"with this param, was direct inserted in rcS.bash and make a new commit for the sitl image
 
 `d1 = net.addDocker('d1', ip='10.0.0.251', dimage="kuros-sitl-192.168.0.3-sys01", dcmd="/bin/bash /root/entrypoint.sh")# port_bindings={'14540/udp':14540}, ports=[(14540, 'udp')],publish_all_ports=True)`


