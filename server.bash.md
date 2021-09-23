!/bin/bash

# storyline: script to make wire guard server

# create a private key
p="$(wg genkey)"

# create a public key
pub="$(echo ${p} | wg pubkey)"

# set the address
address="10.254.132.0/24,172.16.28.0/24"

# set the address
ServerAddress="10.254.132.1/24,172.16.28.1/24"

# set the listening port
lport="4282"

# create format
peerInfo="# ${address} 198.199.97.163:4282 ${pub} 8.8.8.8,1.1.1.1 1280 120 0>
: '
# 10.254.132.0/24,172.16.28.0/24 162.243.2.92:4282
[Interface]
Address = 10.254.132.1/24,172.16.28.1/24
#PostUp = /etc/wireguard/wg-up.bash
#PostDown = /etc/wireguard/wg-down.bash
ListenPort = 4282
PrivateKey = mD0oXx6HLWyrbdnoX3igK/PAy5vdAJDV2AUXZ2eFP0M=

'
echo "${peerInfo}
[Interface]
address = ${ServerAddress}
#PostUp = /etc/wireguard/wg-up.bash
#PostDown = /etc/wireguard/wg-down.bash
ListenPort = ${lport}
PrivateKey = ${p}
" > wg0.conf
