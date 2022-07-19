[[Back|Home]]

## Linux

### Mounting Synology NAS

Instructions for mounting a Synology NAS as a mount in Linux

* Create _/mnt/JNAS_ as mount point 
* Edit _/etc/fstab_ adding line:
  * local.nas.ip.xxx:/volume1/homes /mnt/JNAS nfs       defaults        0 0
* If the IP of the Linux box changes then in Synology _Control Panel->Shared Folder->homes->Edit_ update the IP address.