* CORE>en
* CORE#conf ter
* CORE#conf terminal 
* Enter configuration commands, one per line.  End with CNTL/Z.
* CORE(config)#

`ORE-ISR4321#sh run`
`Building configuration...`

`Current configuration : 2173 bytes`
`!`
`version 15.4`
`no service timestamps log datetime msec`
`no service timestamps debug datetime msec`
`no service password-encryption`
`!`
`hostname CORE-ISR4321`
`!`
`!`
`!`
`!`
`ip dhcp excluded-address 192.168.1.1 192.168.1.10`
`ip dhcp excluded-address 192.168.3.1 192.168.3.10`
`ip dhcp excluded-address 192.168.9.1 192.168.9.10`
`ip dhcp excluded-address 192.168.14.1 192.168.14.10`
`ip dhcp excluded-address 192.168.33.1 192.168.33.10`
`ip dhcp excluded-address 192.168.66.1 192.168.66.10`
`!`
`ip dhcp pool vlan10`
 `network 192.168.1.0 255.255.255.0`
 `default-router 192.168.1.1`
 `dns-server 8.8.8.8`
`ip dhcp pool vlan3`
 `network 192.168.3.0 255.255.255.0`
 `default-router 192.168.3.1`
 `dns-server 8.8.8.8`
`ip dhcp pool vlan9`
 `network 192.168.9.0 255.255.255.0`
 `default-router 192.168.9.8`
 `dns-server 8.8.8.8`
`ip dhcp pool vlan14`
 `network 192.168.14.0 255.255.255.0`
 `default-router 192.168.14.1`
 `dns-server 8.8.8.8`
`ip dhcp pool vlan33`
 `network 192.168.33.0 255.255.255.0`
 `default-router 192.168.33.1`
 `dns-server 8.8.8.8`
`ip dhcp pool vlan66`
 `network 192.168.66.0 255.255.255.0`
 `default-router 192.168.66.1`
 `dns-server 8.8.8.8`
`!`
`!`
`!`
`no ip cef`
`no ipv6 cef`
`!`
`!`
`!`
`!`
`!`
`!`
`!`
`!`
`!`
`!`
`!`
`!`
`spanning-tree mode pvst`
`!`
`!`
`!`
`!`
`!`
`!`
`interface GigabitEthernet0/0/0`
 `no ip address`
 `duplex auto`
 `speed auto`
`!`
`interface GigabitEthernet0/0/0.2`
 `encapsulation dot1Q 2`
 `ip address 192.168.2.2 255.255.255.0`
`!`
`interface GigabitEthernet0/0/0.3`
 `encapsulation dot1Q 3`
 `ip address 192.168.3.1 255.255.255.0`
`!`
`interface GigabitEthernet0/0/0.9`
 `encapsulation dot1Q 9`
 `ip address 192.168.9.8 255.255.255.0`
`!`
`interface GigabitEthernet0/0/0.10`
 `encapsulation dot1Q 10`
 `ip address 192.168.1.1 255.255.255.0`
`!`
`interface GigabitEthernet0/0/0.14`
 `encapsulation dot1Q 14`
 `ip address 192.168.14.1 255.255.255.0`
`!`
`interface GigabitEthernet0/0/0.33`
 `encapsulation dot1Q 33`
 `ip address 192.168.33.1 255.255.255.0`
`!`
`interface GigabitEthernet0/0/0.66`
 `encapsulation dot1Q 66`
 `ip address 192.168.66.1 255.255.255.0`
`!`
`interface GigabitEthernet0/0/1`
 `no ip address`
 `duplex auto`
 `speed auto`
 `shutdown`
`!`
`interface Vlan1`
 `no ip address`
 `shutdown`
`!`
`ip classless`
`!`
`ip flow-export version 9`
`!`
`!`
`!`
`!`
`!`
`!`
`!`
`!`
`line con 0`
`!`
`line aux 0`
`!`
`line vty 0 4`
 `login`
`!`
`!`
`!`
`end`


`CORE-ISR4321#`
