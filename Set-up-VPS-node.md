From a 18.04 Ubuntu

* `lsblk`
* `cfdisk /dev/sda`   (create new partition reducir 1.07T sda2)

* `apt install xfsprogs`
* `mkfs.xfs -i size=512 /dev/sda3`