iptables -nL PREROUTING -t nat --line-numbers

iptables -A PREROUTING -t nat -j DNAT -p tcp --dport 4000 --to-destination 10.20.64.236:443

iptables -A PREROUTING -t nat -j DNAT -p tcp --dport 4100 --to-destination 10.20.64.236:80

iptables -D PREROUTING -t nat -j DNAT -p tcp --dport 4000 --to-destination 10.20.64.236:443

iptables -D PREROUTING -t nat -j DNAT -p tcp --dport 4100 --to-destination 10.20.64.236:80