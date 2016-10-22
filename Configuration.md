#User Environment

1. Edit `/etc/environment`:
        
        # Make vim the default editor
        EDITOR="/usr/bin/vim"
        VISUAL="/usr/bin/vim"
        
#Create the User

1. Create the `marco1475` user:
        
        useradd -m -G users,wheel -s /bin/bash marco1475
        
2. Give the `marco1475` user a password:
        
        passwd marco1475
        
3. Add the `marco1475` user to the `sudoers` file:
        
        Defaults requiretty
        marco1475 ALL=(ALL) ALL
        
#locate

1. Install the `mlocate` package:
        
        pacman -S mlocate
        
2. Run `updatedb` as root to initialize the database:
        
        updatedb
        
3. Make `updatedb` run every few hours:
    - **TODO!!!**

#wget

1. Install the `wget` package:
        
        pacman -S wget
        
#tmux

1. Install the `tmux` package:
        
       pacman -S tmux
       
2. Edit the `~/.tmux.conf` file:
    - **TODO**

#irssi

1. Install the `irssi` package:
        
        pacman -S irssi
        
2. Edit the `~/.irssi/config` file:
    - **TODO**

#Secure Shell

##Installation and Configuration

1. Install the `openssh` package:
        
        pacman -S openssh
        
2. Configure the SSH daemon (`sshd`) by modifying `/etc/ssh/sshd_config`:
        
        Port 6622
        PermitRootLogin no
        ChallengeResponseAuthentication no
        Banner /etc/issue
        AllowUser marco1475
        
3. Start the SSH daemon as a socket (with on-demand daemon instantiation):
    1. Create a drop-in configuration file for the `sshd.socket` service:
            
            systemctl edit sshd.socket
            
    2. Add the following to the configuration file and save it as as `/etc/systemd/system/sshd.socket.d/override.conf`:
            
            [Socket]
            ListenStream=
            ListenStream=6622
            
        - The first `ListenStream=` line is needed to prevent SSH from listening on the default port 22.
    3. Start and enable the service:
        
            systemctl start sshd.socket
            systemctl enable sshd.socket
            
##SSH Keys

1. If you don't have an SSH key, create a public-private key pair:
        
        ssh-keygen -b 4096
        
2. Copy the `id_rsa.pub` public key to the server:
        
        scp ~/.ssh/id_rsa.pub marco1475@babylon5:
        
3. If the user does not have a `~/.ssh` directory, create it:
        
        mkdir ~/.ssh
        chmod 700 ~/.ssh
        
4. Add the public key to the user's `authorized_keys` file on the server:
        
        cat ~/id_rsa.pub >> ~/.ssh/authorized_keys
        rm ~/id_rsa.pub
        chmod 400 ~/.ssh/authorized_keys
        
5. Restart the SSH service:
        
        systemctl restart sshd.socket
        
##Two-factor Authentication

1. Install the `libpam-google-authenticator` package from the [AUR](https://aur.archlinux.org/packages/libpam-google-authenticator/).
    - Run the following after the installation has succeeded:
            
            libtool --finish /usr/lib/security
            
2. Install the `qrencode` package:
        
        pacman -S qrencode
        
3. Edit `/etc/pam.d/sshd`:
    1. Comment out the following line:
            
            #auth include system-remote-login
            
    2. Add the following line right after the just commented-out line:
            
            auth required pam_google_authenticator.so no_increment_hotp
            
4. Generate the secret key file in the user's home directory:
        
        google-authenticator
        
    - Add the account to your Google Authenticator mobile app by scanning the QR code shown.
5. Restart the `sshd.socket` service:
        
        systemctl restart sshd.socket
        