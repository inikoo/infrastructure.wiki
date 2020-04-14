From a 18.04 Ubuntu

* `lsblk`
* `cfdisk /dev/sda`   (create new partition reducir 1.07T sda2)

* `apt install xfsprogs`
* `mkfs.xfs -i size=512 /dev/sda3`
*  echo "/dev/sda3 /export/sda3 xfs defaults 0 0"  >> /etc/fstab
*  mkdir -p /export/sda3 && mount -a && mkdir -p /export/sda3/brick