function security_menu() {

	clear
	echo "[1] list open network sockets"
	echo "[2] check if any user besides root has a UID of 0"
	echo "[3] check last 10 logged in users"
	echo "[4] see current logged in users"
	echo "[5] cisco blocklist genorator"
	echo "[6] Domain URL blocklist generator"
	echo "[7] Windows blocklist generator"
	echo "[8] Exit"
	read -p "Please enter a choice above: " choice

	case "$choice" in

    	1) sudo netstat -plntu |less
    	;;
    	2) grep 'x:0:' /etc/passwd |less
    	;;
    	3) last | head -n 10 |less
    	;;
    	4) w |less
    	;;
    	5) cat badIPs.txt |less
    	;;
    	6) cat badDNs.txt |less
    	;;
    	7) cat badIPs.txt |less
    	;;
    	8) exit 0
    	;;

    	*)
       	invalid_opt

    	;;
	esac

security_menu
}
