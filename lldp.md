<br>yum list installed | grep lldp
<br>rpm -qa | grep lldp
<br>yum search lldpad
<br>yum install -y lldpad
<br>systemctl restart lldpad
<br>systemctl enable lldpad
<br>
<br>vi /etc/rc.d/rc.local 아래 script 추가
<br>
#!/usr/bin/bash<p>
<p>
vendor=`dmidecode -s bios-vendor `<p>
<p>
if [ "$vendor" = "HP" ] ; then<p>
<p>
for my_int in `ls -l /sys/class/net/ | awk '{ print $9 }' | egrep '(ens|eno)'`<p>
do<p>
    lldptool set-lldp -i $my_int adminStatus=rxtx<p>
    lldptool -T -i $my_int -V sysName enableTx=yes<p>
    lldptool -T -i $my_int -V portDesc enableTx=yes<p>
    lldptool -T -i $my_int -V sysDesc enableTx=yes<p>
    lldptool -T -i $my_int -V sysCap enableTx=yes<p>
    lldptool -T -i $my_int -V mngAddr enableTx=yes<p>
done<p>
<p>
else<p>
for my_int in `ls -l /sys/class/net/ | awk '{ print $9 }' | awk '{ if(substr($1,1,1)=="p") print substr($1,1,4) }' | sort | uniq`<p>
do<p>
    lldptool set-lldp -i $my_int adminStatus=rxtx<p>
    lldptool -T -i $my_int -V sysName enableTx=yes<p>
    lldptool -T -i $my_int -V portDesc enableTx=yes<p>
    lldptool -T -i $my_int -V sysDesc enableTx=yes<p>
    lldptool -T -i $my_int -V sysCap enableTx=yes<p>
    lldptool -T -i $my_int -V mngAddr enableTx=yes<p>
done<p>
<p>
fi<p>

. <p>
. <p>
[example] <p>
[root@bslab-nova0104 ~]# lldptool get-lldp -i eno1 adminStatus<p>
adminStatus=rxtx<p>
[root@bslab-nova0104 ~]# lldptool -i eno1 -t -n<p>
Chassis ID TLV<p>