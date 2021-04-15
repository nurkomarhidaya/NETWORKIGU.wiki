!_
* ip dhcp excluded-address 192.168.1.1 192.168.1.10_
* ip dhcp excluded-address 192.168.3.1 192.168.3.10_
* ip dhcp excluded-address 192.168.9.1 192.168.9.10_
* ip dhcp excluded-address 192.168.14.1 192.168.14.10_
* ip dhcp excluded-address 192.168.33.1 192.168.33.10_
* ip dhcp excluded-address 192.168.66.1 192.168.66.10_
*!_
*ip dhcp pool vlan10_
* network 192.168.1.0 255.255.255.0_
* default-router 192.168.1.1_
* dns-server 8.8.8.8_
*ip dhcp pool vlan3_
* network 192.168.3.0 255.255.255.0_
* default-router 192.168.3.1_
* dns-server 8.8.8.8_
*ip dhcp pool vlan9_
* network 192.168.9.0 255.255.255.0_
* default-router 192.168.9.8_
* dns-server 8.8.8.8_
*ip dhcp pool vlan14_
* network 192.168.14.0 255.255.255.0_
* default-router 192.168.14.1_
* dns-server 8.8.8.8_
*ip dhcp pool vlan33_
* network 192.168.33.0 255.255.255.0_
* default-router 192.168.33.1_
* dns-server 8.8.8.8_
*ip dhcp pool vlan66_
* network 192.168.66.0 255.255.255.0_
* default-router 192.168.66.1_
* dns-server 8.8.8.8_
*!_