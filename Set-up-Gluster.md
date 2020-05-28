From a 18.04 Ubuntu

NOte this is obsolete
* `lsblk`
* go recue mode and partition HD
* `apt install xfsprogs`
* `mkfs.xfs -f -i size=512 /dev/sda3`
*  echo "/dev/sda3 /export/sda3 xfs defaults 0 0"  >> /etc/fstab
*  mkdir -p /export/sda3 ; mount -a ; mkdir -p /export/sda3/brick
UNtil here
***
Create partitions + directories
/g1/brick
/g2/brick

***


* apt install software-properties-common
* add-apt-repository ppa:gluster/glusterfs-7
* apt update
* apt install glusterfs-server
* gluster peer probe [name of all othe nodes e.h. node1]

***



gluster volume create au disperse-data 4 redundancy 2 10.0.0.1:/g1/brick 10.0.0.2:/g1/brick 10.0.0.3:/g1/brick 10.0.0.1:/g2/brick 10.0.0.2:/g2/brick 10.0.0.3:/g2/brick force
* gluster volume start au

***
Client set up

* mkdir /data

* mount -t glusterfs 10.0.0.1:/au /mnt/data