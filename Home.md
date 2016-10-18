This Wiki contains all information (instructions, command snippets, and files) necessary to set up a Linux HTPC.

0. [Prerequisites](Prerequisites)
1. [Installation](Installation)
2. [Data Disks](Data Disks)
3. [E-mail Forwarder](E-mail Forwarder)
9. [Common Tasks](Common Tasks)

Ports:  
HTTP: 80  
HTTPS: 443  
FTP: 6621  
SSH: 6622  
???: 14183  
MPD Control: 65534  
MPD Stream: 65535  

#iptables

1. Install the `iptables` package:
        
        pacman -S iptables
        
2. Make sure you create the `/etc/iptables/iptables.rules` file with an empty configuration:
        
        iptables-save > /etc/iptables/iptables.rules
        
3. Run the following commands:
        
        iptables -N TCP
        iptables -N UDP
        
        iptables -P FORWARD DROP
        
        iptables -P OUTPUT ACCEPT
        
        iptables -P INPUT DROP
        iptables -A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
        iptables -A INPUT -i lo -j ACCEPT
        iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
        iptables -A INPUT -p icmp --icmp-type 8 -m conntrack --ctstate NEW -j ACCEPT
        iptables -A INPUT -p udp -m conntrack --ctstate NEW -j UDP
        iptables -A INPUT -p tcp --syn -m conntrack --ctstate NEW -j TCP
        iptables -A INPUT -p udp -j REJECT --reject-with icmp-port-unreachable
        iptables -A INPUT -p tcp -j REJECT --reject-with tcp-reset
        iptables -A INPUT -j REJECT --reject-with icmp-proto-unreachable
        
4. Save the general rules to the configuration file:
        
        iptables-save > /etc/iptables/iptables.rules
        
5. Add port-specific rules to the configuration, in the order of their frequency:
        
        iptables -A TCP -p tcp --dport 80 -j ACCEPT    # HTTP
        iptables -A TCP -p tcp --dport 443 -j ACCEPT   # HTTPS
        iptables -A TCP -p tcp --dport 6622 -j ACCEPT  # SSH
        iptables -A TCP -p tcp --dport 6621 -j ACCEPT  # FTP
        iptables -A TCP -p tcp --dport 65534 -j ACCEPT # MPD Control
        iptables -A TCP -p tcp --dport 65535 -j ACCEPT # MPD Stream
        
6. Save the configuration to the configuration file:
        
        iptables-save > /etc/iptables/iptables.rules
        
7. Prevent `SYN` scans:
        
        iptables -I TCP -p tcp -m recent --update --seconds 60 --name TCP-PORTSCAN -j REJECT --reject-with tcp-reset
        iptables -D INPUT -p tcp -j REJECT --reject-with tcp-reset    # Delete the old rule
        iptables -A INPUT -p tcp -m recent --set --name TCP-PORTSCAN -j REJECT --reject-with tcp-reset
        
8. Prevent `UDP` scans:
        
        iptables -I UDP -p udp -m recent --update --seconds 60 --name UDP-PORTSCAN -j REJECT --reject-with icmp-port-unreachable
        iptables -D INPUT -p udp -j REJECT --reject-with icmp-port-unreachable    # Delete the old rule
        iptables -A INPUT -p udp -m recent --set --name UDP-PORTSCAN -j REJECT --reject-with icmp-port-unreachable
        
9. Ensure the final default rule is the last rule in the configuration:
        
        iptables -D INPUT -j REJECT --reject-with icmp-proto-unreachable
        iptables -A INPUT -j REJECT --reject-with icmp-proto-unreachable
        
10. Save the configuration to the configuration file:
        
        iptables-save > /etc/iptables/iptables.rules
        
11. Start the `iptables` service:
        
        systemctl start iptables.service
        
12. Check on the status of the service (`systemctl status iptables.service`) and if it is running correctly, ensure it starts on boot:
        
        systemctl enable iptables.service
        
#Fail2Ban

