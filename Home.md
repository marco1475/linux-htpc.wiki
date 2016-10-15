This Wiki contains all information (instructions, command snippets, and files) necessary to set up a Linux HTPC.

0. [Prerequisites](Prerequisites)
1. [Installation](Installation)
2. [Data Disks](Data Disks)
3. [E-mail Forwarder](E-mail Forwarder)
9. [Common Tasks](Common Tasks)

#E-mail Forwarder

1. Install `msmtp` and `msmtp-mta`:
        
        pacman -S msmtp msmtp-mta
        
2. Create the `/etc/msmtprc` configuration file:
        
        # Example for a system wide configuration file
        
        # A system wide configuration file is optional.
        # If it exists, it usually defines a default account.
        # This allows msmtp to be used like /usr/sbin/sendmail.
        account default
        
        # The SMTP smarthost.
        host     smtp.gmail.com
        port     587
        from     babylon5server@gmail.com
        user     babylon5server@gmail.com
        password <password>
        
        # Construct envelope-from addresses of the form "user@oursite.example".
        #auto_from on
        #maildomain oursite.example
        
        # Use TLS.
        auth           on
        tls            on
        tls_starttls   on
        tls_trust_file /etc/ssl/certs/ca-certificates.crt
        
        # Syslog logging with facility LOG_MAIL instead of the default LOG_USER.
        syslog LOG_MAIL
        
        # Aliases
        aliases /etc/aliases
        
    - Set the correct file permissions for `/etc/msmtprc`, otherwise `msmtp` will fail:
            
            chmod 600 /etc/msmtprc
            
    - To be able to use GMail's SMTP server you need to allow "Less Secure Apps" in `Settings` > `Security`.
3. Create the `/etc/aliases` configuration file:
        
        root: marco1475@gmail.com
        marco1475: marco1475@gmail.com
        
4. Test the functionality by sending an e-mail:
        
        echo "Hello there from Babylon 5 Server." | msmtp -a default marco1475@gmail.com
        