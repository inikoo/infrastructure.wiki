* a2enmod proxy_wstunnel
* a2enmod proxy_http
* a2enmod remoteip
*  a2enmod rewrite


in php.ini
session.save_handler = memcache
session.save_path = "tcp://10.0.0.1:11211,tcp://10.0.0.4:11211,tcp://10.0.0.6:11211"
upload_max_filesize = 10M
session.gc_maxlifetime = 86400


