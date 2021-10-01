/tmp/emergin>
if [[ $1 == "" ]]
then

    	# what website
    	echo -n "What is the website? "
    	read site

else

    	site="$1"

fi

#extract path
path="$(echo ${site##*/})"

# filename variable
wbsite="/tmp/${path}"

echo "${wbsite}"

#check to see if emerging threats file exist
if [[ -f"${wbsite}" ]]
then

	# prompt if we need to overwrite file
	echo "The file ${wbsite} exist."
	echo -n "Do you want to overwrite it? [Y|N]"
	read to_overwrite

	if [[ "${to_overwrite}" == "N" || "${to_overwrite}" == "" ]]
	then

    	echo "Exit..."
    	exit 0

	elif [[ "${to_overwrite}" == "Y" ]]
	then
    	echo " overwriting file..."
    	wget https://rules.emergingthreats.net/blockrules/emerging-drop.suricata.rules -O /tmp/emerging-drop.suricata.rules

	# if the admin doean't specify a y or a n then error
	else

    	echo "Invalid value"
    	exit 1

	fi

fi
