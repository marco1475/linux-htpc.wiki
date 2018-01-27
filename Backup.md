# Synchronizing Google Drive

1. Install the `drive` Golang script from [odeke-em](https://github.com/odeke-em/drive) from the [AUR](https://aur.archlinux.org/packages/drive/).
    - This will install Go on your machine.
2. Initialize `drive`.
        
        drive init <google_drive_dir>
        
    - Open the URL provided on the command line in a browser logged into your Google account, give `drive` permission to access your Google Drive, and copy and paste the OAuth response key into the command line.


***

Partitioning table

Disk /dev/sda: 111.8GiB

Device      Start       End   Sectors Size Type
/dev/sda1    2048   2099199   2097152   1G EFI System
/dev/sda2 2099200 127928319 125829120  60G Linux filesystem

Disk /dev/sdb: 3.7TiB

Device    Start        End    Sectors Size Type
/dev/sdb1  2048 7813832334 7813830287 3.7T Linux RAID

Disk /dev/sdc: 3.7TiB

Device    Start        End    Sectors Size Type
/dev/sdc1  2048 7813832334 7813830287 3.7T Linux RAID

Disk /dev/md127: 3.7TiB
