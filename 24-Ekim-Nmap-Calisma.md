┌──(root㉿Maxwell)-[/home/maxwell]
└─# sudo nmap --script broadcast-dhcp-discover        
Starting Nmap 7.92 ( https://nmap.org ) at 2022-10-24 05:07 EDT
Pre-scan script results:
| broadcast-dhcp-discover: 
|   Response 1 of 1: 
|     Interface: eth0
|     IP Offered: 192.168.1.16
|     DHCP Message Type: DHCPOFFER
|     Subnet Mask: 255.255.255.0
|     Router: 192.168.1.1
|     Domain Name Server: 192.168.1.1
|     Server Identifier: 192.168.1.1
|_    IP Address Lease Time: 1d00h00m00s
WARNING: No targets were specified, so 0 hosts scanned.
Nmap done: 0 IP addresses (0 hosts up) scanned in 10.26 seconds
                                                                             
┌──(root㉿Maxwell)-[/home/maxwell]
└─# sudo nmap --script=broadcast-dns-service-discovery
Starting Nmap 7.92 ( https://nmap.org ) at 2022-10-24 05:07 EDT
Pre-scan script results:
| broadcast-dns-service-discovery: 
|   224.0.0.251
|     311/tcp adisk
|       Address=192.168.1.8
|     445/tcp smb
|       Address=192.168.1.8
|     6466/tcp androidtvremote2
|       Address=192.168.1.2 2a02:e0:5b4e:4100:eebe:5fff:fefe:2e9b
|     7000/tcp airplay
|       act=2
|       acl=0
|       deviceid=50:ED:3C:38:BE:3C
|       fex=1c9/St5PFbgmIQ
|       features=0x4A7FCFD5,0xB8154FDE
|       rsf=0x8
|       flags=0x204
|       gid=708A0FC5-C9CC-4FF0-A97A-6C34C2C3064D
|       igl=0
|       gcgl=0
|       model=MacBookAir10,1
|       at=4
|       protovers=1.1
|       pi=1f582c50-e250-4f58-b1ab-6d2522f7f7b8
|       psi=C578CE7A-CAD9-48A3-A7AA-1180F81DC995
|       Address=192.168.1.8
|     7000/tcp raop
|       cn=0,1,2,3
|       da=true
|       et=0,3,5
|       ft=0x4A7FCFD5,0xB8154FDE
|       sf=0x204
|       Address=192.168.1.8
|     8009/tcp googlecast
|       id=ef7754538a0b79f14cfc9f916e96680e
|       cd=8FB3AAACBE070C46660EE4B9DABEE7CD
|       rm=F4055AE46C70BBCC
|       Address=192.168.1.2
|     59183/tcp companion-link
|_      Address=192.168.1.8
WARNING: No targets were specified, so 0 hosts scanned.
Nmap done: 0 IP addresses (0 hosts up) scanned in 7.36 seconds
