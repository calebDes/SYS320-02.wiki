#!bin/bash

# sort out duplicate IPs from parsed file and block them
cat blockIPs.txt | awk ' { print $1 } ' | sort -u | tee BadIPs.txt

for eachIP in $(cat BadIPs.txt)
do
    	echo "iptables -A INPUT -s ${eachIP} -j DROP" | tee BadIPs.iptables
done

