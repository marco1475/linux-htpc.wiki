This Wiki contains all information (instructions, command snippets, and files) necessary to set up a Linux HTPC.

0. [Prerequisites](Prerequisites)
1. [Installation](Installation)
9. [Common Tasks](Common Tasks)

#Configuring the System

##Creating the RAID1 Disk Array

1. Install `gptfdisk` and `mdadm`:
        
        pacman -S gptfdisk mdadm
        
2. Partition the disks:
