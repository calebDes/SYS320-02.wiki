#!/bin/bash

#parse apache log

#argument
APACHE_LOG="$1"

#check if file exist
if [[ ! -f ${APACHE_LOG} ]]
then
    	echo "please specify the path to a log file"
    	exit 1
fi

# looking for web scanners
sed -e "s/\[//g" -e "s/\"//g" ${APACHE_LOG} | \
egrep -i "test|shell|echo|passwd|select|phpmyadmin|setup|admin|w00t" | \
awk ' BEGIN { format = "%-15s %-20s %-7s %-6s %-5s %s\n"
            	printf format, "IP", "Date", "Method", "Status", "SIze", "URI"
            	printf format, "--", "----", "------", "------", "----", "---"}

{ printf format, $1, $4, $6, $9, $10, $7 }'
