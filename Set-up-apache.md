* a2enmod proxy_wstunnel
* a2enmod proxy_http
* a2enmod remoteip
*  a2enmod rewrite


in php.ini
session.save_handler = memcache
session.save_path = "tcp://10.0.0.1:11211,tcp://10.0.0.4:11211,tcp://10.0.0.6:11211"
upload_max_filesize = 10M
session.gc_maxlifetime = 86400


php7.4/bionic,bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 all [upgradable from: 7.4.9-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-cli/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-common/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-curl/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-dev/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-fpm/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-gd/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-intl/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-json/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-mbstring/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-mysql/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-opcache/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-pgsql/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-readline/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-soap/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-tidy/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-xml/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-xmlrpc/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
php7.4-zip/bionic 7.4.21-1+ubuntu18.04.1+deb.sury.org+1 amd64 [upgradable from: 7.4.16-1+ubuntu18.04.1+deb.sury.org+1]
proxysql/unknown 2.0.18 amd64 [upgradable from: 2.0.12]