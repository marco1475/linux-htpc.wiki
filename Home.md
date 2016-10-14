This Wiki contains all information (instructions, command snippets, and files) necessary to set up a Linux HTPC.

0. [Prerequisites](Prerequisites)
1. [Installation](Installation)
9. [Common Tasks](Common Tasks)

#Configuring the System

##Creating the RAID1 Disk Array

1. Install `gptfdisk` and `mdadm`:
        
        pacman -S gptfdisk mdadm
        
2. Create a single partition on the first drive:
    1. Start the `gdisk` partitioning utility on the first drive:
            
            gdisk /dev/sdb
            
    2. Create the partition:
        1. Press `n` and hit `Enter` to create a new partition.
        2. Press `Enter` to accept the default partition number (in this case 1).
        3. Press `Enter` again to accept the default first sector (in this case 2048).
        4. Enter `-100M` to set the last sector to be 100 MiB before the last sector, to account for small size differences between identical hard drives.
        5. Enter `fd00` to set the partition type to `Linux RAID`.
    3. Press `p` to print out the partition table:
            
            Number Start (sector) End (sector)    Size Code Name
                 1           2048   7813832334 3.6 TiB FD00 Linux RAID
            
    4. Press `w` to write the partition table to disk.
3. Create a single partition on the second drive:
    1. Start the `gdisk` partitioning utility on the first drive:
            
            gdisk /dev/sdc
            
    2. Create the partition:
        1. Press `n` and hit `Enter` to create a new partition.
        2. Press `Enter` to accept the default partition number (in this case 1).
        3. Press `Enter` again to accept the default first sector (in this case 2048).
        4. Enter `-100M` to set the last sector to be 100 MiB before the last sector, to account for small size differences between identical hard drives.
        5. Enter `fd00` to set the partition type to `Linux RAID`.
    3. Press `p` to print out the partition table:
            
            Number Start (sector) End (sector)    Size Code Name
                 1           2048   7813832334 3.6 TiB FD00 Linux RAID
            
    4. Press `w` to write the partition table to disk.