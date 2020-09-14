1) chage –l 5gnms
useradd 5gnms
Chage –M 90 5gnms (또는 passwd 5gnms –x 60)

2) chage -d 2020-01-01 5gnms

3) chage -l 5gnms
chage -M -1 5gnms
chage -M 99999 5gnms  (=passwd 5gnms –x 99999)
