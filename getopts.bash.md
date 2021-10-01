# bash getopts
while getopts 'hp:w:a:c:' OPTION ; do

	case "$OPTION" in

    	c)
         	egrep -o '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.0/[0-9]{1,2}' ${OPTARG} | sort -u  | tee badIPs.txt

         	# create a firewall ruleset
         	for eachIP in $(cat badIPs.txt)
         	do

            	echo "iptables -A INPUT -s ${eachIP} -j DROP" | tee badIPs.iptables

         	done

    	;;
    	a)
         	egrep -o '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.0/[0-9]{1,2}' ${OPTARG} | sort -u  | tee badIPs.txt

         	# create a firewall ruleset
         	for eachIP in $(cat badIPs.txt)
         	do

            	echo "block in from ${eachIP} to any" | tee -a pf.conf

         	done
    	;;
    	w)
         	egrep -o '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.0/[0-9]{1,2}' ${OPTARG} | sort -u  | tee badIPs.txt

         	# create a firewall ruleset
         	for eachIP in $(cat badIPs.txt)
         	do

            	echo "iptables -A INPUT -s ${eachIP} -j DROP" | tee badIPs.iptables

         	done

    	;;
    	p)   # got stuck here
         	#tried to make an if statement to seporate domain from ip addresses
         	awk -F, '{ print $1 }' ${OPTARG} = line
         	if [ ${line} == ""domain"" ]
         	then
           	awk -F, '{ print $2 }' ${OPTARG} | sort -u  | tee badDNs.txt
           	echo "class-map match-any BAD_URLS"
           	for eachDN in $(cat badDNs.txt)
           	do

             	echo "match protocol http host ${eachDN}"
           	done
         	fi
    	;;
    	h)
        	echo ""
        	echo "Usage: [-a][-w][-c] file "
        	echo ""
        	exit 1
    	;;
    	*)
        	echo "Invalid value."
        	exit 1
    	;;
	esac
done
