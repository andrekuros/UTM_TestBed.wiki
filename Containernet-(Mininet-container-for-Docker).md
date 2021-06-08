https://hub.docker.com/r/containernet/containernet/

run interactive container and directly start containernet example     

``$ docker run --name containernet -it --rm --privileged --pid='host' -v /var/run/docker.sock:/var/run/docker.sock containernet/containernet `` 
  
run interactive container and drop to shell   
``$ docker run --name containernet -it --rm --privileged --pid='host' -v /var/run/docker.sock:/var/run/docker.sock containernet/containernet   /bin/bash``