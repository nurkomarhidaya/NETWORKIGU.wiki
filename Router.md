!
* ip dhcp excluded-address 192.168.1.1 192.168.1.10
* ip dhcp excluded-address 192.168.3.1 192.168.3.10
* ip dhcp excluded-address 192.168.9.1 192.168.9.10
* ip dhcp excluded-address 192.168.14.1 192.168.14.10
* ip dhcp excluded-address 192.168.33.1 192.168.33.10
* ip dhcp excluded-address 192.168.66.1 192.168.66.10
*!
*ip dhcp pool vlan10
* network 192.168.1.0 255.255.255.0
* default-router 192.168.1.1
* dns-server 8.8.8.8
*ip dhcp pool vlan3
* network 192.168.3.0 255.255.255.0
* default-router 192.168.3.1
* dns-server 8.8.8.8
*ip dhcp pool vlan9
* network 192.168.9.0 255.255.255.0
* default-router 192.168.9.8
* dns-server 8.8.8.8
*ip dhcp pool vlan14
* network 192.168.14.0 255.255.255.0
* default-router 192.168.14.1
* dns-server 8.8.8.8
*ip dhcp pool vlan33
* network 192.168.33.0 255.255.255.0
* default-router 192.168.33.1
* dns-server 8.8.8.8
*ip dhcp pool vlan66
* network 192.168.66.0 255.255.255.0
* default-router 192.168.66.1
* dns-server 8.8.8.8
*!