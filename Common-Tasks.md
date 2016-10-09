#Scrolling Through Console Output

`Shift` + `PgUp` or `PgDn` will scroll through the console log.

#Securely wiping a disk

    dd if=/dev/urandom of=/dev/sdX bs=512

- Find out the `bs` value by running `fdisk -l /dev/sdX` and look for the "physical sector size".
- To check on the progress of `dd`, run the following command **in a separate terminal**:
        
        kill -USR1 $(pgrep dd)

#Getting the UUIDs of Partitions
    
    lsblk -no name,uuid
    
#Open and Closing an Encrypted Partition (with LUKS)

    cryptsetup open --type luks /dev/sdaX <dev-mapper-name>
    
- The partition appears under `/dev/mapper/<dev-mapper-name>`
    
    cryptsetup close <dev-mapper-name>
    
#Updating `systemd-boot`

- `systemd-boot` assumes the EFI System Partition is mounted on `/boot`, which is not true in our case (it's on `/esp` and `/boot` is `mount`-bound to `/boot`.
- You have to pass `--path` to the update call:
        
        bootctl --path=/esp update
        
