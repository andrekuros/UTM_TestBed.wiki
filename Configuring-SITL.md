## Selecting Initialization Params

File to Set Initial Params:  
/root/Firmware/build/px4_sitl_default/etc/init.d-posix/rcS  
      
    param set MAV_SYS_ID $((px4_instance+1))  
    param set MAV_PROTO_VER 2
    

***
    


