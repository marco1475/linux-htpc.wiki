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

#CPU Monitoring

1. Install the `lm_sensors` package:
        
        pacman -S lm_sensors
        
2. Run `sensors-detect` and hit `Enter` to accept all the defaults, which will generate the following `/etc/conf.d/lm_sensors` file:
        
        HWMON_MODULES="coretemp nct6775"
        
3. You can run the `sensors` command to test whether the sensors work.

#HDD Monitoring

1. Install the `smartmontools` and `hddtemp` packages:
        
        pacman -S smartmontools hddtemp
        
2. You can run the `hddtemp /dev/sd(b|c)` command to make sure the spinning drives' sensors work and the `smartctl -a /dev/sda` command to get the S.M.A.R.T. information, including the temperature, of the SSD.
3. Set up the `smartd` daemon to monitor the drives' S.M.A.R.T. attributes:
    1. Edit the `/etc/smartd.conf` configuration file:
            
            DEVICESCAN -a -m marco1475@gmail.com -n standby,24,q -o on -s (S/../../1/12|L/../01/./09) -S on -W 4,40,45
            
        - `-a` monitor all attributes
        - `-m` send alert e-mails to `marco1475@gmail.com` (add `-M test` to send a test e-mail when the service starts)
        - `-n` do not check attributes when the disk is in `standby` mode (or any lower mode, such as `off` or `sleep`), unless it happened `24` times, but be `q`uiet about missing the attribute checks (do not log them)
        - `-o` automatic offline data collection is `on`
        - `-s` schedule a short test every Monday at noon and a long test every 1st of the month at 9am (`T/MM/DD/d/HH`, i.e. type, month, day, day of the week, hour)
        - `S` automatic attribute autosave is `on`
        - `W` warn about temperature changes of `4` degrees or more between runs, log when the temperature reaches `40` degrees, and log and e-mail if the temperature reaches `45` degrees
    2. Create the `/etc/default/smartmontools` file to change the default frequency of status checks from 1800 seconds (30 minutes) to 3600 seconds (1 hour):
            
            SMARTD_ARGS="-i 21600"  Check status every 21600 seconds (3 hours)
            
    3. Run the daemon:
            
            systemctl start smartd.service
            
    4. Check the status of the service and the log for any errors:
            
            systemctl status smartd.service
            journalctl -u smartd
            
    5. Add the `smartd` daemon to the startup sequence:
            
            systemctl enable smartd.service
            
#Reporting

1. Copy `compose_email.sh`, `cpu_temperature.sh`, `hdd_temperature.sh`, `raid_check.sh`, `send_interval_email.sh`, `send_timed_email.sh`, and `tmp_usage.sh` to `/usr/local/bin` and make them executable (`chmod +x`).
2. Create `.service` and `.timer` files in `/etc/systemd/system` for each of the scripts you wish to run repeatedly:
    - `.service` files:
        
        [Unit]
        Description=\<description\>
        
        [Service]
        Type=oneshot
        ExecStart=/usr/local/bin/\<script\>.sh
        
    - `.timer` files:
        
        [Unit]
        Description=\<description\>
        
        [Timer]
        OnUnitActivateSec=\<time\> -or- OnCalendar=\<time\>
        
        [Install]
        WantedBy=timers.target
        
3. Notify `systemd` that new services were added:
        
        systemctl daemon-reload
        
4. Start and enable services using `systemctl`:
        
        systemctl start <service_name>.timer
        systemctl enable <service_name>.timer
        
5. You check active timers by calling `systemctl list-timers`.