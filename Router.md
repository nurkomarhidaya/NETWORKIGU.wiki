_!_
_* ip dhcp excluded-address 192.168.1.1 192.168.1.10_
_* ip dhcp excluded-address 192.168.3.1 192.168.3.10_
_* ip dhcp excluded-address 192.168.9.1 192.168.9.10_
_* ip dhcp excluded-address 192.168.14.1 192.168.14.10_
_* ip dhcp excluded-address 192.168.33.1 192.168.33.10_
_* ip dhcp excluded-address 192.168.66.1 192.168.66.10_
_*!_
_*ip dhcp pool vlan10_
_* network 192.168.1.0 255.255.255.0_
_* default-router 192.168.1.1_
_* dns-server 8.8.8.8_
_*ip dhcp pool vlan3_
_* network 192.168.3.0 255.255.255.0_
_* default-router 192.168.3.1_
_* dns-server 8.8.8.8_
_*ip dhcp pool vlan9_
_* network 192.168.9.0 255.255.255.0_
_* default-router 192.168.9.8_
_* dns-server 8.8.8.8_
_*ip dhcp pool vlan14_
_* network 192.168.14.0 255.255.255.0_
_* default-router 192.168.14.1_
_* dns-server 8.8.8.8_
_*ip dhcp pool vlan33_
_* network 192.168.33.0 255.255.255.0_
_* default-router 192.168.33.1_
_* dns-server 8.8.8.8_
_*ip dhcp pool vlan66_
_* network 192.168.66.0 255.255.255.0_
_* default-router 192.168.66.1_
_* dns-server 8.8.8.8_
_*!_