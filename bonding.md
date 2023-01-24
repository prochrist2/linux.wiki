<br>lsmod | grep bonding
<br>modprobe bonding


<br>[root@nova010 network-scripts]# cat ifcfg-bond1
<br>DEVICE=bond1
<br>NAME=bond1
<br>TYPE=Bond
<br>IPADDR=128.0.1.10
<br>NETMASK=255.255.0.0
<br>ONBOOT=yes
<br>BOOTPROTO=none
<br>BONDING_OPTS="mode=1 miimon=100 fail_over_mac=1 primary=ens33"
<br>
<br>
<br>[root@nova010 network-scripts]# 
<br>[root@nova010 network-scripts]# cat ifcfg-ens33
<br>TYPE=Ethernet
<br>BOOTPROTO=none
<br>NAME=ens33
<br>DEVICE=ens33
<br>ONBOOT=yes
<br>MASTER=bond1
<br>SLAVE=yes
<br>[root@nova010 network-scripts]# cat ifcfg-ens36
<br>TYPE=Ethernet
<br>BOOTPROTO=none
<br>NAME=ens36
<br>DEVICE=ens36
<br>ONBOOT=yes
<br>MASTER=bond1
<br>SLAVE=yes
<br>[root@nova010 network-scripts]# 
<br>



bonding 모듈 삭제
<br>rmmod bonding
<br>lsmod | grep bond