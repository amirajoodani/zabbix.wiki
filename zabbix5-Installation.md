# zabbix
* zabbix version 5 - centos8 - mysql - apache 

* yum install epel-release

* Install Zabbix repository : 

`rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/8/x86_64/zabbix-release-5.0-1.el8.noarch.rpm`

`dnf clean all`

* Install Zabbix server, frontend, agent :

`dnf install zabbix-server-mysql zabbix-web-mysql zabbix-apache-conf zabbix-agent`

* Create initial database: 

`sudo yum install mariadb-server`

`sudo mysql_secure_installation`

`systemctl start mariadb`

`systemctl enable mariadb`

`mysql -u root -p`

`mysql> create database zabbix character set utf8 collate utf8_bin;`

`mysql> create user zabbix@localhost identified by 'password';`

`mysql> grant all privileges on zabbix.* to zabbix@localhost;`

`mysql> quit;`

* systemctl start mariadb

* Edit file /etc/yum.repos.d/zabbix.repo and enable zabbix frontend repository 

[zabbix-frontend]

..

..

enabled=1

..

..

* On Zabbix server host import initial schema and data. You will be prompted to enter your newly created password.

`zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix`

* Configure the database for Zabbix server

* Edit file /etc/zabbix/zabbix_server.conf

`DBPassword=password`

* Configure PHP for Zabbix frontend
* Edit file /etc/php-fpm.d/zabbix.conf, **uncomment** and set the right timezone for you.

`; php_value[date.timezone] = Asia/Tehran`

* edit file /etc/opt/rh/rh-php72/php-fpm.d/zabbix.conf(**uncomment** and set right time zone)

`; php_value[date.timezone] = Asia/Tehran`

* Edit file /etc/zabbix/zabbix_server.conf

DBHost=localhost

DBName=zabbix

DBUser=zabbix

DBPasword=password

* start zabbix server and agent proccess:

`systemctl restart zabbix-server zabbix-agent httpd rh-php72-php-fpm php-fpm`

`systemctl restart zabbix-server zabbix-agent httpd rh-php72-php-fpm php-fpm`

* connect to zabbix web : https://ip/zabbix





