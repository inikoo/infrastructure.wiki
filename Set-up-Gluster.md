From a 18.04 Ubuntu

* `lsblk`
* go recue mode and partition HD
* `apt install xfsprogs`
* `mkfs.xfs -f -i size=512 /dev/sda3`
*  echo "/dev/sda3 /export/sda3 xfs defaults 0 0"  >> /etc/fstab
*  mkdir -p /export/sda3 ; mount -a ; mkdir -p /export/sda3/brick