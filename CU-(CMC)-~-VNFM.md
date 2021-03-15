while(1>0); date; do curl -X GET https://10.20.73.60:9090/vnfsso/test -kvg; date; sleep 1; done   ## 10.20.73.60 CMC IP

root@done-cucp005-ss-cmc-00:/home/lteuser> cptdump -i any port 9090 -vvxx -s 0 -w 0313_2_cmc.cap