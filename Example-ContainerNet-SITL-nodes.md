## Run ContainerNet with Share
```
sudo docker run --name containernet -it --rm --privileged --pid='host' -v /share:/containernet/examples -v /var/run/docker.sock:/var/run/docker.sock containernet/containernet /bin/bash
```     
 add Nat faltou
sudo apt-get install ifupdown



## Python Example Code
```
from mininet.net import Containernet
from mininet.node import Controller
from mininet.cli import CLI
from mininet.link import TCLink
from mininet.log import info, setLogLevel
setLogLevel('info')

net = Containernet(controller=Controller)
info(' Adding controllern')
net.addController('c0')
info(' Adding docker containersn')
d11 = net.addDocker('d11', ip='10.0.0.151', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 11 --gip 192.168.0.6 --gport 14550 --aip 192.168.0.6 --aport 14540 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d12 = net.addDocker('d12', ip='10.0.0.152', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 12 --gip 192.168.0.6 --gport 14550 --aip 192.168.0.6 --aport 14540 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d13 = net.addDocker('d13', ip='10.0.0.153', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 13 --gip 192.168.0.6 --gport 14550 --aip 192.168.0.6 --aport 14540 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],

d21 = net.addDocker('d21', ip='10.0.0.154', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 21 --gip 192.168.0.6 --gport 14551 --aip 192.168.0.6 --aport 14541 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d22 = net.addDocker('d22', ip='10.0.0.155', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 22 --gip 192.168.0.6 --gport 14551 --aip 192.168.0.6 --aport 14541 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d23 = net.addDocker('d23', ip='10.0.0.156', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 23 --gip 192.168.0.6 --gport 14551 --aip 192.168.0.6 --aport 14541 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d24 = net.addDocker('d24', ip='10.0.0.157', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 24 --gip 192.168.0.6 --gport 14551 --aip 192.168.0.6 --aport 14541 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],

d31 = net.addDocker('d31', ip='10.0.0.158', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 31 --gip 192.168.0.6 --gport 14552 --aip 192.168.0.6 --aport 14542 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d32 = net.addDocker('d32', ip='10.0.0.159', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 32 --gip 192.168.0.6 --gport 14552 --aip 192.168.0.6 --aport 14542 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d33 = net.addDocker('d33', ip='10.0.0.160', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 33 --gip 192.168.0.6 --gport 14552 --aip 192.168.0.6 --aport 14542 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d34 = net.addDocker('d34', ip='10.0.0.161', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 34 --gip 192.168.0.6 --gport 14552 --aip 192.168.0.6 --aport 14542 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d35 = net.addDocker('d35', ip='10.0.0.162', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 35 --gip 192.168.0.6 --gport 14552 --aip 192.168.0.6 --aport 14542 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],
d36 = net.addDocker('d36', ip='10.0.0.163', dimage="px4-gazeboheadless-custom", dcmd="/bin/bash /root/entrypoint.sh --sysid 36 --gip 192.168.0.6 --gport 14552 --aip 192.168.0.6 --aport 14542 --speed 1 --param \"MPC_XY_CRUISE 20\" --param \"MIS_DIST_1WP 3000\" --param \"MPC_XY_VEL_MAX 20\" --param \"MIS_DIST_WPS 3000\"")#, port_bindings={'14550/udp':14550}, ports=[(14550, 'udp')],

#info(' Adding switchesn')
s1 = net.addSwitch('s1')
s2 = net.addSwitch('s2')
s3 = net.addSwitch('s3')

#info(' Creating linksn')
net.addLink(d11, s1)
net.addLink(d12, s1)
net.addLink(d13, s1)

net.addLink(d21, s2)
net.addLink(d22, s2)
net.addLink(d23, s2)
net.addLink(d24, s2)


net.addLink(d31, s3)
net.addLink(d32, s3)
net.addLink(d33, s3)
net.addLink(d34, s3)
net.addLink(d35, s3)
net.addLink(d36, s3)

net.addLink(s1, s2, cls=TCLink, delay='5ms', bw=1)
net.addLink(s1, s3, cls=TCLink, delay='5ms', bw=1)
net.addLink(s2, s3, cls=TCLink, delay='5ms', bw=1)

info(' Starting network')
net.start()
info(' Testing connectivityn')
net.ping([d11, d33])
info(' Running CLIn')
CLI(net)
info(' Stopping network')
net.stop()
```