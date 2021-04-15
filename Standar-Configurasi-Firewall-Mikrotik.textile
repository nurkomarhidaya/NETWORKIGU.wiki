### SSH Brute force
/ip firewall filter
add action=jump chain=input comment="Jump to TCP" disabled=no jump-target=tcp \
    protocol=tcp
add action=jump chain=forward disabled=no jump-target=tcp protocol=tcp
add action=passthrough chain=tcp comment="SSH brute forcers" disabled=no \
    dst-port=22 protocol=tcp
add action=jump chain=tcp disabled=no dst-port=22 jump-target=ssh-check \
    protocol=tcp
add action=drop chain=ssh-check disabled=no dst-port=22 protocol=tcp \
    src-address-list=ssh_blacklist
add action=add-src-to-address-list address-list=ssh_blacklist \
    address-list-timeout=1h chain=ssh-check connection-state=new disabled=no \
    dst-port=22 protocol=tcp src-address-list=ssh_stage3
add action=add-src-to-address-list address-list=ssh_stage3 \
    address-list-timeout=1m chain=ssh-check connection-state=new disabled=no \
    dst-port=22 protocol=tcp src-address-list=ssh_stage2
add action=add-src-to-address-list address-list=ssh_stage2 \
    address-list-timeout=1m chain=ssh-check connection-state=new disabled=no \
    dst-port=22 protocol=tcp src-address-list=ssh_stage1
add action=add-src-to-address-list address-list=ssh_stage1 \
    address-list-timeout=1m chain=ssh-check connection-state=new disabled=no \
    dst-port=22 protocol=tcp
add action=return chain=ssh-check comment="Akhir SSH Rules" disabled=no



### Telnet Brute Force
/ip firewall filter
add action=passthrough chain=tcp comment="Telnet brute forcers" disabled=no dst-port=23 protocol=tcp
add action=jump chain=tcp disabled=no dst-port=23 jump-target=telnet-check protocol=tcp
add action=drop chain=telnet-check disabled=no dst-port=23 protocol=tcp src-address-list=\
    telnet_blacklist
add action=add-src-to-address-list address-list=telnet_blacklist address-list-timeout=1h chain=\
    telnet-check connection-state=new disabled=no dst-port=23 protocol=tcp src-address-list=\
    telnet_stage3
add action=add-src-to-address-list address-list=telnet_stage3 address-list-timeout=1m chain=\
    telnet-check connection-state=new disabled=no dst-port=23 protocol=tcp src-address-list=\
    telnet_stage2
add action=add-src-to-address-list address-list=telnet_stage2 address-list-timeout=1m chain=\
    telnet-check connection-state=new disabled=no dst-port=23 protocol=tcp src-address-list=\
    telnet_stage1
add action=add-src-to-address-list address-list=telnet_stage1 address-list-timeout=1m chain=\
    telnet-check connection-state=new disabled=no dst-port=23 protocol=tcp
add action=return chain=telnet-check comment="Akhir Telnet Rules" disabled=no

### FTP Brute Force
/ip firewall filter
add action=passthrough chain=tcp comment="FTP brute forcers" dst-port=21 protocol=tcp
add action=jump chain=tcp dst-port=21 jump-target=ftp-check protocol=tcp
add action=drop chain=ftp-check dst-port=21 protocol=tcp src-address-list=ftp_blacklist
add action=add-src-to-address-list address-list=ftp_blacklist address-list-timeout=1h chain=\
    ftp-check connection-state=new dst-port=21 protocol=tcp src-address-list=ftp_stage3
add action=add-src-to-address-list address-list=ftp_stage3 address-list-timeout=1m chain=ftp-check \
    connection-state=new dst-port=21 protocol=tcp src-address-list=ftp_stage2
add action=add-src-to-address-list address-list=ftp_stage2 address-list-timeout=1m chain=ftp-check \
    connection-state=new dst-port=21 protocol=tcp src-address-list=ftp_stage1
add action=add-src-to-address-list address-list=ftp_stage1 address-list-timeout=1m chain=ftp-check \
    connection-state=new dst-port=21 protocol=tcp
add action=return chain=ftp-check comment="Akhir FTP Rules"

### Filter Mainstream Spam
/ ip firewall filter 
add chain=input src-address=0.0.0.0/0 dst-address=0.0.0.0/0 action=jump \
    jump-target=blocked comment="" disabled=no 
add chain=forward src-address=0.0.0.0/0 dst-address=0.0.0.0/0 action=jump \
    jump-target=blocked comment="" disabled=no 
add chain=output src-address=0.0.0.0/0 dst-address=0.0.0.0/0 action=jump \
    jump-target=blocked comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=135-139 action=drop comment="Messenger Worm" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    src-port=135-139 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=135-139 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    dst-port=135-139 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=445 action=drop comment="Blaster Worm" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    src-port=445 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=445 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    dst-port=445 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=16471 action=drop comment="Blaster Worm" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    src-port=16471 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=16471 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    dst-port=16471 action=drop comment="" disabled=no
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=5678 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    src-port=5678 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=5678 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    dst-port=5678 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=1433-1434 action=drop comment="Worm" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=1433-1434 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=593 action=drop comment="Worm" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=593 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=1024-1030 action=drop comment="Worm" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=1024-1030 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    src-port=1024-1030 action=drop comment="Worm" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    dst-port=1024-1030 action=drop comment="" disabled=no
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=1080 action=drop comment="MyDoom" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=1080 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    src-port=1080 action=drop comment="MyDoom" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    dst-port=1080 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=1214 action=drop comment="Worm" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=1214 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=1363-1364 action=drop comment="ndm server-request" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=1363-1364 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=1368 action=drop comment="screen cast" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=1368 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=1373 action=drop comment="hromgrafx" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=1373 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=1377 action=drop comment="cichlid" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=1377 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=2745 action=drop comment="Bagle Virus" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=2745 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=2283 action=drop comment="Dumaru Y." disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=2283 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=2535 action=drop comment="Beagle" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=2535 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=2745 action=drop comment="Beagle.C-K" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=2745 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=3127 action=drop comment="MyDoom" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=3127 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=3410 action=drop comment="Backdoor OptixPro" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=3410 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=4444 action=drop comment="Worm" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=4444 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    src-port=4444 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=udp \
    dst-port=4444 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=5554 action=drop comment="Sasser" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=5554 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=8866 action=drop comment="Beagle.B" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=8866 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=9898 action=drop comment="Dabber.A-B" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=9898 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=10080 action=drop comment="MyDoom.B" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=10080 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=12345 action=drop comment="Netbus" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=12345 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=17300 action=drop comment="Kuang2" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=17300 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=27374 action=drop comment="SubSeven" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=27374 action=drop comment="" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    src-port=65506 action=drop comment="PhatBot, AgoBot, GaoBot" disabled=no 
add chain=blocked src-address=0.0.0.0/0 dst-address=0.0.0.0/0 protocol=tcp \
    dst-port=65506 action=drop comment="" disabled=no 

