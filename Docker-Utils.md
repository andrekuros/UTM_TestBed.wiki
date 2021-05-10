* ## Commands to install Docker in different Folders (execute as administrator):

`mklink /j "C:\ProgramData\Docker" "D:\Programas\Data\Docker"`  
`mklink /j "C:\ProgramData\DockerDesktop" "D:\Programas\Data\DockerDesktop"`  
`mklink /j "C:\Program Files\Docker" "D:\Programas\Docker"`  
`mklink /j "C:\Users\andre\AppData\Local\Docker" "D:\Programas\Docker\Data\User"`  

***

* ## Configuration Docker Desktop Wsl to Ubuntu:

soon

* ## Containers in Use
docker pull radarku/ardupilot-sitl


* ## Config WSL for windows

In the Search box next to the Windows Menu, type Turn Windows Features On Or Off and hit enter.
A window will pop up with a list of folders with checkboxes next to them.
Scroll down and check the boxes for
* Virtual Machine Platform
* Windows Hypervisor Platform
* Windows Subsystem for Linux
If you are running Windows as a Virtual Machine (unlikely), also enable
Containers
> Hyper-V (and as many sub-items as you can activate)
Once this operation is complete, you will need to restart your system and then continue the steps below
NOTE: This page might not open after restart, so be sure to make note of the url or bookmark it.
