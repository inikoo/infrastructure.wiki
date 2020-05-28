From a 18.04 Ubuntu

***
Create partitions + directories
/g1/brick
/g2/brick

***


* apt install software-properties-common
* add-apt-repository ppa:gluster/glusterfs-7
* apt update
* apt install glusterfs-server
* gluster peer probe [name of all other nodes e.h. 10.0.0.2]

***



gluster volume create au disperse-data 4 redundancy 2 10.0.0.1:/g1/brick 10.0.0.2:/g1/brick 10.0.0.3:/g1/brick 10.0.0.1:/g2/brick 10.0.0.2:/g2/brick 10.0.0.3:/g2/brick force
* gluster volume start au

***
Client set up

* mkdir /data
***
* Add to /etc/fstab
`
10.0.0.1:/au /data glusterfs defaults,_netdev 0 0
`