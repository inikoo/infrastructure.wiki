From a 18.04 Ubuntu

* `lsblk`
* go recue mode and partition HD
* `apt install xfsprogs`
* `mkfs.xfs -f -i size=512 /dev/sda3`
*  echo "/dev/sda3 /export/sda3 xfs defaults 0 0"  >> /etc/fstab
*  mkdir -p /export/sda3 ; mount -a ; mkdir -p /export/sda3/brick
* apt install software-properties-common
* add-apt-repository ppa:gluster/glusterfs-7
* apt update
* apt install glusterfs-server
* gluster peer probe [name of all othe nodes e.h. node1]

***

* sudo gluster volume create au_0 replica 3 arbiter 1 node4:/export/sda3/b1 node6:/export/sda3/b1 node5:/export/sda3/b1

gluster volume create au2 disperse-data 4 redundancy 2 node2:/export/sda3/brick node3:/export/sda3/brick node4:/export/sda3/brick node2:/export/sda4/brick node3:/export/sda4/brick node4:/export/sda4/brick

* gluster volume start au_0

***
Client set up

* mkdir -p /mnt/glusterfs

* mount -t glusterfs -o backupvolfile-server=node6,use-readdirp=no,log-level=WARNING,log-file=/var/log/gluster.log node4:/au_0 /mnt/glusterfs