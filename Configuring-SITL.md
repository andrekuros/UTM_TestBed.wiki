## Selecting Initialization Params

File to Set Initial Params:  
/root/Firmware/build/px4_sitl_default/etc/init.d-posix/rcS  
/root/Firmware/build/px4_sitl_default/etc/init.d-posix/px4-rc.params
/root/Firmware/build/px4_sitl_default/etc/init.d-posix/px4-rc.mavlink
      
    param set MAV_SYS_ID $((px4_instance+1))  
    param set MAV_PROTO_VER 2

MIS_DIST_1WP 3000
MIS_DIST_WPS 3000
MPC_XY_VEL_MAX 20
MPC_XY_CRUISE 20

X4 uses the normal MAVLink module to connect to ground stations and external developer APIs like MAVSDK or ROS
Ground stations listen to PX4's remote UDP port: 14550
External developer APIs listen to PX4's remote UDP port: 14540. For multi-vehicle simulations, PX4 sequentially allocates a separate remote port for each instance from 14540 to 14549 (additional instances all use port 14549).
PX4 defines a number of local UDP ports (14580,18570), which are sometimes used when networking with PX4 running in a container or virtual machine. These are not recommended for "general" use and may change in future.
    


