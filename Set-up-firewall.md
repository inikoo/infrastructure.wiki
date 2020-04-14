* sudo ufw default deny incoming
* sudo ufw default allow outgoing
* ufw allow ssh
* ufw enable
* ufw allow in "Apache Full"  (need apache apt install apache2)
* ufw allow from 10.0.0.0/24
* ufw allow from [Repeal for each node ip]  to any port 655
 