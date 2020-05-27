
/etc/netplan/01-netcfg.yaml 

    enp1s0: 
      addresses:
        - 10.0.0.1/24	

Install tinc using 
geko:~/ansible-tinc$ ansible-playbook site.yml

***
* sudo ufw default deny incoming
* sudo ufw default allow outgoing
* sudo ufw allow ssh
* sudo ufw enable
* sudo ufw allow from 10.0.0.0/24
* sudo ufw allow from _Public_Ip_ to any port 655
* sudo ufw allow http
* sudo ufw allow  8880

***
in /etc/hosts

`_Public_Ip_ _Public_Name_`

`10.0.0._x_ ha ` 

***
* sudo hostnamectl set-hostname _server-name_
* sudo apt install net-tools
* sudo systemctl start tinc@knet
* sudo systemctl enable tinc@knet
