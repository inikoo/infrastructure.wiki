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



gluster volume create au disperse-data 4 redundancy 2 10.0.0.1:/gbrick1/au 10.0.0.2:/gbrick1/au 10.0.0.3:/gbrick1/au 10.0.0.1:/gbrick2/au 10.0.0.2:/gbrick2/au 10.0.0.3:/gbrick2/au
* gluster volume start au_0

***
Client set up

* mkdir -p /mnt/glusterfs

* mount -t glusterfs -o backupvolfile-server=node6,use-readdirp=no,log-level=WARNING,log-file=/var/log/gluster.log node4:/au_0 /mnt/glusterfs