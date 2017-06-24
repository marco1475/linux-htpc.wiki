# iptables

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
        
# Fail2Ban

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
        
# Secure Shell

## Creating Keys

1. Create a public-private key pair:
        
        ssh-keygen -b 4096
        
    - Use RSA, because DSA has been deprecated due to security concerns, ECDSA may also have security flaws, and Ed25519 isn't widely established.
    - Use 4096 bit key size, because NSA Fact Sheet Suite B Cryptography suggests a minimum 3072-bit modulus for RSA.
    - The private SSH key should have permissions `700`, so it's readable by only the user.
    - On Windows, use [`PuTTYgen`](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) to convert the `id_rsa` key to a `.ppk` key usable with [`PuTTY`](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html). 
        
2. Copy the public key (`id_rsa.pub`) to the remote machine and add it to that machine's user's `~/.ssh/authorized_keys` file.
        
        ~/.ssh/authorized_keys << id_rsa.pub
        
3. Copy the private key (`id_rsa`) to the local machine's `~/.ssh` directory and use it connect to the remote machine:
        
        ssh -p <port> <user>@<remote-machine>
        
## Adding Two-factor Authentication

1. Install the `libpam-google-authenticator` package from the [AUR](https://aur.archlinux.org/packages/libpam-google-authenticator/).
    - Run the following after the installation has succeeded:
            
            libtool --finish /usr/lib/security
            
2. Install the `qrencode` package:
        
        pacman -S qrencode
        
3. Edit `/etc/ssh/sshd_config`:
        
        ChallengeResponseAuthentication yes
        AuthenticationMethods publickey,keyboard-interactive:pam
        
4. Edit `/etc/pam.d/sshd`:
    1. Comment out the following line:
            
            #auth include system-remote-login
            
    2. Add the following line right after the just commented-out line:
            
            auth required pam_google_authenticator.so no_increment_hotp
            
4. Generate the secret key file in the user's home directory:
        
        google-authenticator
        
    - Add the account to your Google Authenticator mobile app by scanning the QR code shown.
5. Restart the `sshd.socket` service:
        
        systemctl restart sshd.socket
        
### File Transfer

- The two-factor authentication (key-pair + Google Authenticator) makes SFTP connections using (S)FTP clients more complicated:
    - Using "interactive" (or "prompt" or "keyboard") authentication modes won't work, because the first authentication level is the key pair.
    - However, using the "key' authentication mode will fail, because it doesn't answer the server's second, interactive prompt for the Google Authenticator passcode.
    - The solution is to use an SSH authentication agent (e.g. [`Pageant`](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)) to provide the key automatically and then select the "interactive" authentication mode, which will ask you for the Google Authenticator passcode.

# Pretty Good Privacy

## About

PGP keys have three parts:
1. a single master key,
2. one or more subkeys, and
3. one or more UserIDs.

The master key's private half proves ownership of the PGP key and is used to add/remove subkeys and sign/certify other people's keys. The master key does not need to be present for every day signing and encryption. It should be kept offline and only used to add or revoke subkeys or certify another person's PGP key.

Subkeys can be used to sign data, encrypt data and/or for authentication. The lifetime and purpose (sign, encrypt, authenticate) of a subkey is controlled by the master key. Subkeys can be added or removed from the PGP key only by using the master key.

UserIDs are used to identify the owner of the PGP key. The UserID contains the name and e-mail address of the person who owns the PGP key. UserIDs are added to a PGP key using the master key.

Since subkeys can be used for encryption/decryption and signing without the presence of the master key, the daily-used PGP key should not contain the master key. The master key controls the validity and lifetime of subkeys, so should the daily-used PGP key be stolen or compromised, the safely-stored master key can be used to revoke the compromised subkeys and create new ones. This avoids the need to re-generate the whole PGP key.

## Methodology

You want to generate the following keys:

1. Master key:
    - Used only for certifying new subkeys and other people's PGP keys, i.e. not daily use.
    - Generated by GPG with a 1 year validity.
    - Kept on an air-grapped, offline, encrypted USB drive.
2. Encryption subkey:
    - Used for encrypting and decrypting data.
    - Generated by GPG with a 1 year validity.
    - The same copy is shared across all Yubikeys. (This makes it easier to deal with encrypted data - others have only one encryption key to "target" (as opposed to one-per-Yubikey) and each Yubikey will decrypt all data for you.)
3. Signing subkey:
    - Used for signing data.
    - Generated on each Yubikey with a 1 year validity.
    - The private key never leaves the Yubikey and it is impossible to extract it.
4. Authentication subkey:
    - Used for authentication (SSH logins).
    - Generated on each Yubikey with a 1 year validity.
    - The private key never leaves the Yubikey and it is impossible to extract it.

A `gpg`-like output of the desired state:

    sec  rsa4096/MASTER_KEY
         created: 2017-06-18  expires: 2018-06-18  usage: C   
         trust: ultimate      validity: ultimate
    sub  rsa2048/ENCRYPTION_SUBKEY
         created: 2017-06-18  expires: 2018-06-18  usage: E   
         card-no: 1234 56789001
         card-no: 1234 56789002
    sub  rsa2048/SIGNING_SUBKEY1
         created: 2017-06-18  expires: 2018-06-18  usage: S   
         card-no: 1234 56789001
    sub  rsa2048/AUTHENTICATION_SUBKEY1
         created: 2017-06-18  expires: 2018-06-18  usage: A   
         card-no: 1234 56789001
    sub  rsa2048/SIGNING_SUBKEY2
         created: 2017-06-18  expires: 2018-06-18  usage: S   
         card-no: 1234 56789002
    sub  rsa2048/AUTHENTICATION_SUBKEY2
         created: 2017-06-18  expires: 2018-06-18  usage: A   
         card-no: 1234 56789002
    [ultimate] (1). Marek Vojtko <marek@vojtko.com>

Ideally you want to create your master key and all subkeys on an offline, air-gapped machine and generate them directly onto the encrypted USB drive that will be used as the master key backup.

## Preparing the Environment

1. Boot into a LiveCD environment (in this case, `Ubuntu 17.04 (Zesty Zapus)`).
2. Connect to the internet.
3. Install the required software:
    1. Navigate to `Settings` -> `Software and Updates` and ensure that the following checkboxes are enabled:
        - Canonical-supported free and open-source software (main)
        - Community-maintained free and open-source software (universe)
        - Proprietary drivers for devices (restricted)
        - Software restricted by copyright or legal issues (multiverse)
    2. Open the Terminal and install the necessary software:
            
            sudo apt-get install scdaemon opensc pcsc-tools
            
4. Disconnect from the internet and disable networking altogether.
5. Plug in the USB drive where you wish to store the master key.
6. Encrypt the USB drive.
    1. Determine the label of the USB drive:
            
            lsblk
            
        - Be aware that the LiveCD installation is running off of a different USB drive; do not confuse them!
    2. Start the `fdisk` partitioning utility:
            
            sudo fdisk /dev/sdX
            
        - If there are any partitions present remove them by creating a new, empty GUID partition table (`o`) and writing it to disk (`w`).
    3. Create a new partition.
        1. Press `n` and hit `Enter` to create a new partition.
        2. Press `Enter` to create a primary partition.
        3. Press `Enter` to accept the default partition number (in this case 1).
        4. Press `Enter` again to accept the default first sector (in this case 2048).
        5. Press `Enter` again to accept the default last sector.
        5. Press `w` to write the partition table to disk.
    4. Create a LUKS container on the new partition:
            
            sudo cryptsetup luksFormat /dev/sdX1
            
    5. Open the LUKS container:
            
            sudo cryptsetup luksOpen /dev/sdX1 encrypted-backup
            
    6. Create a filesystem within the LUKS container:
            
            sudo mkfs.ext3 /dev/mapper/encrypted-backup -L BACKUP
            
    7. Close the LUKS container:
            
            sudo cryptsetup luksClose encrypted-backup
            
7. Unplug the USB drive and plug it back in.
    - The LiveCD environment should recognize the encrypted partition, ask you for the password, and automatically mount it under `/media/ubuntu/BACKUP`.
8. Ensure that the generated keys will be stored on the encrypted USB drive:
        
        sudo mkdir /media/ubuntu/BACKUP/.gnupg
        ln -s /media/ubuntu/BACKUP/.gnupg .gnupg
        sudo chown -R $(whoami):$(whoami) ~/.gnupg
        sudo chmod 700 ~/.gnupg
        
9. Set GnuPG to prefer strong hash and encryption algorithms:
        
        echo "cert-digest-algo SHA512" >> .gnupg/gpg.conf
        echo "default-preference-list SHA512 SHA384 SHA256 SHA224 AES256 AES192 AES CAST5 ZLIB BZIP2 ZIP Uncompressed" >> .gnupg/gpg.conf
        
## Generate the master key

1. Start the `gpg` utility in expert mode:
        
        gpg --expert --full-gen-key
        
2. Select option `(8) RSA (set your own capabilities)`.
3. Using the toggles `s`, `e`, and `a` change the `Current allowed actions` to just `Certify` and quit (`q`) when done.
4. Select a keysize of `4096`.
    - The individual subkeys can have a max. keysize of 2048 because of Yubikey restrictions, but the master key can be of any size.
5. Select a 1-year validity period (`1y`).
6. Construct a user ID based on your name and e-mail address.
7. Enter a passphrase.
8. Generate a lot of entropy.
9. The master key should like something like this (with `MASTER_KEY` being the keys identifier):
        
        pub   rsa4096 2017-06-18 [C] [expires: 2018-06-18]
              MASTER_KEY
	uid                      Marek Vojtko <marek@vojtko.com>
        