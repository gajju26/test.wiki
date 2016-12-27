## Building Zabbix server

Below versions of Zabbix server are available in respective distributions at the time of this recipe creation:

*    Ubuntu 16.04 has `2.4.7`

The instructions provided below specify the steps to build Zabbix server version 3.2.1 on the IBM z Systems for Ubuntu 16.04.

_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

##Step 1: Building and Installing Zabbix agent
		
####1.1) Install dependencies

* Ubuntu 16.04  
```shell
	 sudo apt-get -y update 
	 sudo apt-get -y install wget curl vim gcc make snmp snmptrapd ceph \
          libmysqld-dev libmysqlclient-dev libxml2-dev libsnmp-dev libcurl3 libcurl4-openssl-dev \ 
          git apache2 php php-mysql libapache2-mod-php mysql-server \
          php7.0-xml php7.0-gd php-bcmath php-mbstring 
``` 
####1.2) Edit configuration file `/etc/apache2/apache2.conf` as follows.

* Ubuntu 16.04
    * Add the server name at the end of the configuration file.
	 ```shell
	 ServerName localhost
	 ```	
	* Enable the php module by adding the below lines at the end of the configuration file.
		```shell
		AddType application/x-httpd-php .php
	  
		<Directory />
		DirectoryIndex index.php 
		</Directory>
		```
	
####1.3) Download and install Zabbix server
```shell
     cd /<source_root>/
	 wget http://sourceforge.net/projects/zabbix/files/ZABBIX%20Latest%20Stable/3.2.1/zabbix-3.2.1.tar.gz/download
	 tar -xvf download
	 cd /<source_root>/zabbix-3.2.1
	 ./configure --enable-server --with-mysql --enable-ipv6 --with-net-snmp --with-libcurl --with-libxml2
	 make
	 sudo make install
```
####1.4) Create a 'zabbix' user required to start Zabbix server daemon
```shell
	 sudo groupadd zabbix
	 sudo useradd -g zabbix zabbix
```
####1.5) Start httpd server
```shell
	 sudo service apache2 start           
```
####1.6) Start mysql server
```shell
	 sudo service mysql start
```
####1.7) Create database and grant privileges to 'zabbix' user	
```shell
	 sudo /usr/bin/mysql -uroot -p -e "create database zabbixdb" && sudo /usr/bin/mysql -uroot -p -e "create user 'zabbix'@'localhost' identified by 'pass4root'"
	 sudo /usr/bin/mysql -uroot -p -e "grant all privileges on zabbixdb.* to 'zabbix'@'localhost' identified by 'pass4root' with GRANT OPTION"
```
####1.8) Restore the default mysql database provided by zabbix
```shell
	 cd /<source_root>/zabbix-3.2.1/database/mysql
	 mysql -uzabbix -ppass4root zabbixdb < schema.sql
	 mysql -uzabbix -ppass4root zabbixdb < images.sql
	 mysql -uzabbix -ppass4root zabbixdb < data.sql
```
####1.9) Make the following changes in the `/usr/local/etc/zabbix_server.conf` file 
```shell
     * Edit database name 'DBName=zabbixdb'
     * Edit DBuser name  'DBUser=zabbix'
     * Edit database password 'DBPassword=pass4root'
```
####1.10) Make the following changes in the `/etc/php/7.0/apache2/php.ini` file
```shell
     * Uncomment and set: date.timezone = 'Asia/Kolkata'
	 * Change 'max_execution_time' from 30 to 300
	 * Change 'max_input_time' from 60 to 300
	 * Change 'post_max_size' from 8M to 16M
```
####1.11) Installing Zabbix web interface
```shell
	 cd /<source_root>/zabbix-3.2.1/frontends/php/
	 sudo mkdir -p /var/www/html/zabbix
	 sudo cp -rf * /var/www/html/zabbix/
	 cd /var/www/html/zabbix
	 sudo chown -R zabbix:zabbix conf
	 sudo chmod -R 777 conf
	 sudo chmod -R 755 /var/run/mysqld/
```


##Step 2: Other

	
####2.1) Start zabbix server  
	
* Ubuntu 16.04
```shell
	 zabbix_server
	 sudo service apache2 restart  
	 sudo service mysql restart
```
####2.2) Verify the installed Zabbix server version with the following command:
```shell
	 zabbix_server -V
```
####2.3) After starting Zabbix server, direct your Web browser to the Zabbix Console by using following URL. 
```shell
	 http://<HOST_IP>/zabbix
```
_**Note:**_ Configure DB Connection by the details created in Section 3.5.
####2.4) Login to Zabbix using below default credentials.
* User : Admin
* Password : zabbix

	 
#### Reference:
https://www.zabbix.com/documentation/3.2/manual/installation/



