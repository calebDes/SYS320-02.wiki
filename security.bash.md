#!/bin/bash

#security check list

#Ensure IP forwarding is disabled
ip_forward=$(sysctl net.ipv4.ip_forward)
ip_forward2=$(grep "net\.ipv4\.ip_forward" /etc/sysctl.conf /etc/sysctl.d/*)
if [[ $ip_forward != "net.ipv4.ip_forward = 0" ]]
then
  echo "Remediation: ip forwarding"
  echo "Set the following parameter in /etc/sysctl.conf or a /etc/sysctl.d/* file: net.ipv4.ip_forward = 0"
  echo "run these commands after: sysctl -w net.ipv4.ip_forward=0   sysctl -w net.ipv4.route.flush=1"
  echo ""
elif [[ $ip_forward2 != "net.ipv4.ip_forward = 0" ]]
then
  echo "Remediation:"
  echo "Set the following parameter in /etc/sysctl.conf or a /etc/sysctl.d/* file:"
  echo "run these commands after: sysctl -w net.ipv4.ip_forward=0   sysctl -w net.ipv4.route.flush=1"
  echo ""
fi

#Ensure ICMP redirects are not accepted
redirects1=$(sysctl net.ipv4.conf.all.accept_redirects)
redirects2=$(sysctl net.ipv4.conf.default.accept_redirects)
redirects3=$(grep "net\.ipv4\.conf\.all\.accept_redirects" /etc/sysctl.conf
/etc/sysctl.d/*)
redirects4=$(grep "net\.ipv4\.conf\.default\.accept_redirects" /etc/sysctl.conf
/etc/sysctl.d/*)
if [[ $redirects1 != "net.ipv4.conf.all.accept_redirects = 0" ]]
then
  echo "Remediation: ICMP redirects"
  echo "Set the following parameters in /etc/sysctl.conf or a /etc/sysctl.d/* file:"
  echo "net.ipv4.conf.all.accept_redirects = 0"
  echo "net.ipv4.conf.default.accept_redirects = 0"
  echo "or run commands:"
  echo "sysctl -w net.ipv4.conf.all.accept_redirects=0"
  echo "sysctl -w net.ipv4.conf.default.accept_redirects=0"
  echo "sysctl -w net.ipv4.route.flush=1"
  echo ""
elif [[ $redirects2 != "net.ipv4.conf.default.accept_redirects = 0" ]]
then
  echo "Remediation: ICMP redirects"
  echo "Set the following parameters in /etc/sysctl.conf or a /etc/sysctl.d/* file:"
  echo "net.ipv4.conf.all.accept_redirects = 0"
  echo "net.ipv4.conf.default.accept_redirects = 0"
  echo "or run commands:"
  echo "sysctl -w net.ipv4.conf.all.accept_redirects=0"
  echo "sysctl -w net.ipv4.conf.default.accept_redirects=0"
  echo "sysctl -w net.ipv4.route.flush=1"
  echo ""
elif [[ $redirects3 != "net.ipv4.conf.all.accept_redirects= 0" ]]
then
  echo "Remediation: ICMP redirects"
  echo "Set the following parameters in /etc/sysctl.conf or a /etc/sysctl.d/* file:"
  echo "net.ipv4.conf.all.accept_redirects = 0"
  echo "net.ipv4.conf.default.accept_redirects = 0"
  echo "or run commands:"
  echo "sysctl -w net.ipv4.conf.all.accept_redirects=0"
  echo "sysctl -w net.ipv4.conf.default.accept_redirects=0"
  echo "sysctl -w net.ipv4.route.flush=1"
  echo ""
elif [[ $redirects4 != "net.ipv4.conf.default.accept_redirects= 0" ]]
then
  echo "Remediation: ICMP redirects"
  echo "Set the following parameters in /etc/sysctl.conf or a /etc/sysctl.d/* file:"
  echo "net.ipv4.conf.all.accept_redirects = 0"
  echo "net.ipv4.conf.default.accept_redirects = 0"
  echo "or run commands:"
  echo "sysctl -w net.ipv4.conf.all.accept_redirects=0"
  echo "sysctl -w net.ipv4.conf.default.accept_redirects=0"
  echo "sysctl -w net.ipv4.route.flush=1"
  echo ""
fi

#Ensure permissions on /etc/crontab are configured
crontab=$(stat /etc/crontab)
if [[ $crontab != "Access: (0600/-rw-------) Uid: ( 0/ root) Gid: ( 0/ root)" ]]
then
  echo "Remediation: crontab"
  echo "run commands:"
  echo "chown root:root /etc/crontab"
  echo "chmod og-rwx /etc/crontab"
  echo ""
fi

#Ensure permissions on /etc/cron.hourly are configured
cronh=$(stat /etc/cron.hourly)
if [[ $cronh != "Access: (0700/drwx------) Uid: ( 0/ root) Gid: ( 0/ root)" ]]
then
  echo "Remediation: cron.hourly"
  echo "run commands:"
  echo "chown root:root /etc/cron.hourly"
  echo " chmod og-rwx /etc/cron.hourly"
  echo ""
fi

#Ensure permissions on /etc/cron.daily are configured
crond=$(stat /etc/cron.daily)
if [[ $crond != "Access: (0700/drwx------) Uid: ( 0/ root) Gid: ( 0/ root)" ]]
then
  echo "Remediation: cron.daily"
  echo "run commands:"
  echo "chown root:root /etc/cron.daily"
  echo "chmod og-rwx /etc/cron.daily"
  echo ""
fi

#Ensure permissions on /etc/cron.weekly are configured
cronw=$(stat /etc/cron.weekly)
if [[ $cronw != "Access: (0700/drwx------) Uid: ( 0/ root) Gid: ( 0/ root)" ]]
then
  echo "Remediation: cron.weekly"
  echo "run commands: "
  echo "chown root:root /etc/cron.weekly"
  echo "chmod og-rwx /etc/cron.weekly"
  echo ""
fi

#Ensure permissions on /etc/cron.monthly are configured
cronm=$(stat /etc/cron.monthly)
if [[ $cronm != "Access: (0700/drwx------) Uid: ( 0/ root) Gid: ( 0/ root)" ]]
then
  echo "Remediation: cron.monthly"
  echo "run commands: "
  echo "chown root:root /etc/cron.monthly"
  echo "chmod og-rwx /etc/cron.monthly"
  echo ""
fi

#Ensure permissions on /etc/passwd are configured
passwd=$(stat /etc/passwd)
if [[ $passwd != "Access: (0644/-rw-r--r--) Uid: ( 0/ root) Gid: ( 0/ root)" ]]
then
  echo "Remediation: etc/passwd"
  echo "run commands: "
  echo "chown root:root /etc/passwd"
  echo "chmod 644 /etc/passwd"
  echo ""
fi

#Ensure permissions on /etc/shadow are configured
shadow=$(stat /etc/shadow)
if [[ $shadow != "Access: (0640/-rw-r-----) Uid: ( 0/ root) Gid: ( 42/ shadow)" ]]
then
  echo "Remediation: etc/shadow"
  echo "run commands: "
  echo "chown root:shadow /etc/shadow"
  echo "chmod o-rwx,g-wx /etc/shadow"
  echo ""
fi

#Ensure permissions on /etc/group are configured
group=$(stat /etc/group)
if [[ $group != "Access: (0644/-rw-r--r--) Uid: ( 0/ root) Gid: ( 0/ root)" ]]
then
  echo "Remediation: etc/group"
  echo "run commands: "
  echo "chown root:root /etc/group"
  echo "chmod 644 /etc/group"
  echo ""
fi

#Ensure permissions on /etc/gshadow are configured
gshadow=$(stat /etc/gshadow)
if [[ $gshadow != "Access: (0640/-rw-r-----) Uid: ( 0/ root) Gid: ( 42/ shadow)" ]]
then
  echo "Remediation: etc/gshadow"
  echo "run commands: "
  echo "chown root:shadow /etc/gshadow"
  echo "chmod o-rwx,g-rw /etc/gshadow"
  echo ""
fi

#Ensure permissions on /etc/passwd- are configured
passwd5=$(stat /etc/passwd-)
if [[ $passwd5 != "Access: (0644/-rw-r--r--) Uid: ( 0/ root) Gid: ( 0/ root)" ]]
then
  echo "Remediation: etc/passwd-"
  echo "run commands: "
  echo "chown root:root /etc/passwd-"
  echo "chmod u-x,go-wx /etc/passwd-"
  echo ""
fi

#Ensure permissions on /etc/shadow- are configured
shadow5=$(stat /etc/shadow-)
if [[ $shadow5 != "Access: (0640/-rw-r-----) Uid: ( 0/ root) Gid: ( 42/ shadow)" ]]
then
  echo "Remediation: etc/shadow-"
  echo "run commands: "
  echo "chown root:shadow /etc/shadow-"
  echo "chmod o-rwx,g-rw /etc/shadow-"
  echo ""
fi

#Ensure permissions on /etc/group- are configured
group5=$(stat /etc/group-)
if [[ $group5 != "Access: (0644/-rw-r--r--) Uid: ( 0/ root) Gid: ( 0/ root)" ]]
then
  echo "Remediation: etc/group-"
  echo "run command: "
  echo "chown root:root /etc/group-"
  echo "chmod u-x,go-wx /etc/group-"
  echo ""
fi

#Ensure permissions on /etc/gshadow- are configured
gshadow5=$(stat /etc/gshadow-)
if [[ $gshadow5 != "Access: (0640/-rw-r-----) Uid: ( 0/ root) Gid: ( 42/ shadow)" ]]
then
  echo "Remediation: etc/gshadow-"
  echo "run commands: "
  echo "chown root:shadow /etc/gshadow-"
  echo "chmod o-rwx,g-rw /etc/gshadow-"
  echo ""
fi

#Ensure no legacy "+" entries exist in /etc/passwd
leg_pass=$(grep '^\+:' /etc/passwd)
if [[ $leg_pass != "" ]]
then
  echo "Remediation: legacy /etc/passwd"
  echo "Remove any legacy '+' entries from /etc/passwd if they exist."
  echo ""
fi

#Ensure no legacy "+" entries exist in /etc/shadow
leg_shadow=$(grep '^\+:' /etc/shadow)
if [[ $leg_shadow != "" ]]
then
  echo "Remediation: legacy /etc/shadow"
  echo "Remove any legacy '+' entries from /etc/shadow if they exist."
  echo ""
fi

#Ensure no legacy "+" entries exist in /etc/group
leg_group=$(grep '^\+:' /etc/group)
if [[ $leg_group != "" ]]
then
  echo "Remediation: legacy /etc/group"
  echo "Remove any legacy '+' entries from /etc/group if they exist."
  echo ""
fi

#Ensure root is the only UID 0 account
rot=$(cat /etc/passwd | awk -F: '($3 == 0) { print $1 }')
if [[ $rot != "root" ]]
then
  echo "Remediation: UID root"
  echo "Remove any users other than root with UID 0 or assign them a new UID if appropriate."
  echo ""
fi
