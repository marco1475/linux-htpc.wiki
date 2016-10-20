This Wiki contains all information (instructions, command snippets, and files) necessary to set up a Linux HTPC.

1. [Prerequisites](Prerequisites)
2. [Installation](Installation)
3. [Data Disks](Data Disks)
4. [Configuration](Configuration)
5. [Monitoring](Monitoring)
6. [Security](Security)
9. [Common Tasks](Common Tasks)

ToDo:
- "User Environment"
    - Create user.
    - Sudoers.
    - Set vim as default editor.
    - Install mlocate, run updatedb, figure out how to run updatedb regularly.
    - IRC chat.
    - SSH, FTP, Samba.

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

1. Install the `fail2ban` package:
        
        pacman -S fail2ban
        
2. Harden the `fail2ban` service:
    1. Create a drop-in configuration file for the `fail2ban` service:
            
            systemctl edit fail2ban
            
    2. In the text editor that opened, add the following lines:
            
            [Service]
            CapabilityBoundingSet=CAP_DAC_READ_SEARCH CAP_NET_ADMIN CAP_NET_RAW
            ReadOnlyDirectories=/
            ReadWriteDirectories=/var/run/fail2ban /var/lib/fail2ban /tmp /var/log/fail2ban.log
            
3. Make sure to reload the `systemd` daemon to make it aware of the drop-in configuration file:
        
        systemctl daemon-reload
        
4. Create a new `/etc/fail2ban/jail.d/ssh-iptables.conf` local `jail` file:
        
        [DEFAULT]
        ignoreip = 127.0.0.1/8 192.168.1.3/24
        bantime = 600
        
        [sshd]
        enabled = true
        filter = sshd
        action = iptables[name=SSH, port=6622, protocol=tcp]
                 sendmail-whois[name=SSH, dest=marco1475@gmail.com, sender=babylon5server@gmail.com]
        backend = systemd
        maxretry = 5
        
    - By default `%(sshd_backend)s` is set to `auto`, which will try to use `pyinotify`, `gamin`, and `polling`, but not `systemd`.
    - When using the `systemd` backend, specifying `logpath` for a jail is not valid.
5. Start the `fail2ban` service:
        
        systemctl start fail2ban.service
        
6. Check on the status of the service (`systemctl status fail2ban.service`) and if it is running correctly, ensure it starts on boot:
        
        systemctl enable fail2ban.service
        