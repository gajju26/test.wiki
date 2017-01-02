## Building Zabbix server

Below versions of Zabbix server are available in respective distributions at the time of this recipe creation:

*    Ubuntu 16.04/16.10 has `2.4.7`

The instructions provided below specify the steps to build Zabbix server version 3.2.1 on the IBM z Systems for RHEL 7.1/7.2/7.3, SLES 12/12-SP1/12-SP2, Ubuntu 16.04/16.10.

_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

##Step 1: Building and Installing Zabbix server
		
####1.1) Install dependencies

* Ubuntu 16.04/16.10 
```shell
   sudo apt-get update 
   sudo apt-get -y install wget curl vim gcc make snmp snmptrapd ceph libmysqld-dev libmysqlclient-dev\
        libxml2-dev libsnmp-dev libcurl3 libcurl4-openssl-dev git apache2 php php-mysql \ 
        libapache2-mod-php mysql-server php7.0-xml php7.0-gd php-bcmath php-mbstring 
``` 
* RHEL 7.1/7.2/7.3
```shell
   sudo yum update
   sudo yum install -y wget curl vim gcc make net-snmp.s390x  net-snmp-devel.s390x mariadb mariadb-server.s390x\
        mariadb-devel.s390x php-mysql.s390x mariadb-libs.s390x git httpd.s390x php php-mysql \ 
        libcurl-devel.s390x libxml2-devel.s390x php-xml.s390x php-gd.s390x php-bcmath php-mbstring 
``` 
* SLES 12
```shell
   sudo zypper update
   sudo zypper install -y tar wget curl vim gcc make net-snmp net-snmp-devel mariadb libmysqld-devel  net-tools \
        git apache2 apache2-devel apache2-mod_php5 php5 php5-mysql php5-xmlreader php5-xmlwriter php5-gd \
        php5-bcmath php5-mbstring php5-ctype php5-sockets php5-gettext libcurl-devel libxml2  libxml2-devel 
```
* SLES 12-SP1/12-SP2
```shell
   sudo zypper update
   sudo zypper install -y tar wget curl vim gcc make net-snmp net-snmp-devel net-tools mariadb libmysqld-devel \
        git apache2 apache2-devel libcurl-devel libxml2 libxml2-devel libtool pcre pcre-devel git-core \
        autoconf libexpat-devel freetype freetype-devel  libjpeg-devel libpng-devel freetype2 freetype2-devel
```
* Build and Install PHP (SLES 12-SP1/12-SP2)
```shell
   cd <source_root>
   wget http://www.php.net/distributions/php-5.6.8.tar.gz 
   tar xvzf php-5.6.8.tar.gz && cd php-5.6.8
   sudo ./configure --prefix=/usr/local/php --with-apxs2=/usr/sbin/apxs2 --with-config-file-path=/usr/local/php --with-mysql --with-gd --with-zlib  --with-gettext --enable-bcmath --enable-mbstring --enable-sockets  --with-jpeg-dir --with-png-dir --with-jpeg-dir=/usr/include/jpeglib.h --enable-gd-native-ttf --enable-ctype  --with-mysqli --with-freetype-dir=/usr/lib
   make  
   sudo make install
```
```shell
   sudo cp /<source_root>/php-5.6.8/php.ini-development /usr/local/php/php.ini   (for SLES 12-SP1/12-SP2 only)
```
####1.2) Make changes in the configuration file

* Ubuntu 16.04/16.10

       * Edit configuration file `/etc/apache2/apache2.conf` as follows.         
	
	 * Add the server name at the end of the configuration file and enable the php module.
         ```diff
               # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
         +    ServerName localhost
         +    AddType application/x-httpd-php .php
         +    <Directory />
         +    DirectoryIndex index.php 
         +    </Directory>
  
         ```

* RHEL 7.1/7.2/7.3

 1 . Create a new zabbix directory. 
    ```  	 
     sudo mkdir -p /var/www/html/zabbix
    ```
 2 . Edit configuration file `/etc/httpd/conf/httpd.conf` as follows.   

	 * Replace  `/var/www/html` by `/var/www/html/zabbix`
         
     ```diff
           # symbolic links and aliases may be used to point to other locations.
           #
     -    DocumentRoot "/var/www/html"
     +    DocumentRoot "/var/www/html/zabbix"
     ``` 
         
     ```diff
           # Further relax access to the default document root:
     -    <Directory "/var/www/html">
     +    <Directory "/var/www/html/zabbix">
     ```

	 * Add the server name at the end of the configuration file and enable the php module.
     ```diff
           IncludeOptional conf.d/*.conf
     +    ServerName localhost
     +    <Directory />
     +    DirectoryIndex index.php 
     +    </Directory>
     ```	
* SLES 12

 1 . Create a new zabbix directory.  
    ```
     sudo mkdir -p /srv/www/htdocs/zabbix
    ```
 2 . Replace  `/srv/www/htdocs` by `/srv/www/htdocs/zabbix` in `/etc/apache2/default-server.conf`
 
   ```diff
   -    DocumentRoot "/srv/www/htdocs"
   +    DocumentRoot "/srv/www/htdocs/zabbix"
         #
         # Configure the DocumentRoot 
         #
   -    <Directory "/srv/www/htdocs">
   +    <Directory "/srv/www/htdocs/zabbix">

   ```

 3 . Edit configuration file `/etc/apache2/httpd.conf` as follows.
  
	 * Remove below line 
 
	```
	   Include /etc/apache2/sysconfig.d/include.conf
	``` 
 
	 * Enable the php module by adding the below lines at the end of the configuration file.
	 ```diff
           #     /etc/sysconfig/apache2 -- this will make system updates
           #     easier :)
	 +    AddType application/x-httpd-ph .php
	 +    <Directory /> 
	 +    DirectoryIndex index.php index.html
	 +    </Directory>
	
	 ```
	 * Include below line in `/etc/apache2/sysconfig.d/loadmodule.conf` 
 
		```
		 LoadModule php5_module /usr/lib64/apache2/mod_php5.so
		```

	 * Enable php module by the command 
		````
		 sudo a2enmod php
		```     

* SLES 12-SP1/12-SP2

 1 . Create a new zabbix directory.  
    ```
     sudo mkdir -p /srv/www/htdocs/zabbix
    ```
 2 . Replace  `/srv/www/htdocs` by `/srv/www/htdocs/zabbix` in `/etc/apache2/default-server.conf`
   ```diff
   -    DocumentRoot "/srv/www/htdocs"
   +    DocumentRoot "/srv/www/htdocs/zabbix"
         #
         # Configure the DocumentRoot 
         #
   -    <Directory "/srv/www/htdocs">
   +    <Directory "/srv/www/htdocs/zabbix">
   ```

 3 . Edit configuration file `/etc/apache2/httpd.conf` as follows.  
    
	 * Enable the php module by adding the below lines at the end of the configuration file.

	 ```diff
           #     /etc/sysconfig/apache2 -- this will make system updates
           #     easier :)
	 +    AddType application/x-httpd-php .php
	 +    <Directory /> 
	 +    DirectoryIndex index.php 
	 +    </Directory>
	 +    LoadModule php5_module /usr/lib64/apache2/libphp5.so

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
_**Note:**_ Zabbix server needs `http` service to run on web browser. 
```shell
   sudo service apache2 start          (for Ubuntu 16.04/16.10) 
   sudo /usr/sbin/httpd -D BACKGROUND  (for RHEL 7.1/7.2/7.3, SLES 12-SP1/12-SP2)
   sudo /usr/sbin/httpd2 -D BACKGROUND (for SLES 12)
```
####1.6) Initialize MySQL server
_**Note:**_ For Zabbix server daemon and Zabbix frontend, a database is required.
```shell
   sudo service mysql start                     (for Ubuntu 16.04/16.10) 
   sudo /usr/bin/mysql_install_db --user=mysql  (for RHEL 7.1/7.2/7.3, SLES 12/12-SP1/12-SP2)
        
```


####1.7) Update password for root user (for RHEL 7.1/7.2/7.3,SLES 12/12-SP1/12-SP2)
```shell
   sudo mkdir -p  /var/log/mysql   (for SLES 12/12-SP1/12-SP2)	 
   sudo /usr/bin/mysqld_safe --user=mysql & 

```

####1.8) Create database and grant privileges to 'zabbix' user	
	

```shell	 
   sudo /usr/bin/mysql -uroot -p -e "create database zabbixdb" && sudo /usr/bin/mysql -uroot -p -e "create user 'zabbix'@'localhost' identified by 'pass4root'"
   sudo /usr/bin/mysql -uroot -p -e "grant all privileges on zabbixdb.* to 'zabbix'@'localhost' identified by 'pass4root' with GRANT OPTION"
```
_**Note:**_ Above commands will prompt for password.Press `Enter` button if you did not set any password for root user.
####1.9) Restore the default mysql database provided by zabbix
```shell
   cd /<source_root>/zabbix-3.2.1/database/mysql
   mysql -uzabbix -ppass4root zabbixdb < schema.sql
   mysql -uzabbix -ppass4root zabbixdb < images.sql
   mysql -uzabbix -ppass4root zabbixdb < data.sql
```
####1.10) Edit `/usr/local/etc/zabbix_server.conf` file 
  ```diff
     # Default:
     # DBName=
-    DBName=zabbix
+    DBName=zabbixdb
     ### Option: DBSchema
```
     
```diff
     # Default:
     # DBPassword
+    DBPassword=pass4root
     ### Option: DBSocket
```
####1.11) Edit `php.ini` file
```shell
   Make below changes to `/etc/php/7.0/apache2/php.ini` file   (for Ubuntu 16.04/16.10)
   Make below changes to `/etc/php.ini` file                   (for RHEL 7.1/7.2/7.3)
   Make below changes to `/etc/php5/apache2/php.ini` file      (for SLES 12)
   Make below changes to `/usr/local/php/php.ini` file         (for SLES 12-SP1/12-SP2)
 
```

  ```diff
     ; http://php.net/date.timezone
-    ;date.timezone =
+    date.timezone = 'Asia/Kolkata'
     ; http://php.net/date.default-latitude
```  
_**Note:**_ Update appropriate time zone by modifying above mentioned line.    
  ```diff
     ; Note: This directive is hardcoded to 0 for the CLI SAPI
-    max_execution_time = 30
+    max_execution_time = 300
     ; Maximum amount of time each script may spend parsing request data. It's a good
```
  ```diff
     ; http://php.net/max-input-time
-    max_input_time = 60
+    max_input_time = 300
     ; Maximum input variable nesting level
```

  ```diff
     ; http://php.net/post-max-size
-    post_max_size = 8M
+    post_max_size = 16M
     ; Automatically add files before PHP document.
```
_**Note:**_ Change below mentioned line only on SLES12-SP1/12-SP2 along with the above modifications.    
  ```diff
     ; http://php.net/always-populate-raw-post-data
-    ;always_populate_raw_post_data = -1
+    always_populate_raw_post_data = -1
```
####1.12) Installing Zabbix web interface
* RHEL 7.1/7.2/7.3, Ubuntu 16.04/16.10
```shell
   cd /<source_root>/zabbix-3.2.1/frontends/php/
   sudo cp -rf * /var/www/html/zabbix/
   cd /var/www/html/zabbix
```	
* SLES 12/12-SP1/12-SP2
```shell
   cd /<source_root>/zabbix-3.2.1/frontends/php/
   sudo cp -rf * /srv/www/htdocs/zabbix	
   cd /srv/www/htdocs/zabbix
``` 
_**Note:**_ Change permissions of below files to access zabbixdb database 
	 
* Ubuntu 16.04/16.10

```shell         
         
   sudo chown -R zabbix:zabbix conf
   sudo chmod -R 777 conf
   sudo chmod -R 777 /var/run/mysqld/
```
	 
* RHEL 7.1/7.2/7.3

```shell
   sudo chown -R zabbix:zabbix conf
   sudo chmod -R 777 conf
   sudo chmod -R 777 /var/run/mariadb/ 
   sudo chmod -R 777 /var/lib/mysql/
```
* SLES 12/12-SP1/12-SP2

```shell
   sudo chown -R zabbix:zabbix conf	 
   sudo chmod -R 777 conf
   sudo chmod -R 777 /var/run/mysql/ 
   sudo chmod -R 777 /var/lib/mysql/
```

##Step 2: Start the daemon and install frontend

	
####2.1) Start zabbix server and restart http service
	
```shell
   zabbix_server
   sudo service apache2 restart  (for Ubuntu 16.04/16.10)
   sudo httpd -k restart         (for RHEL 7.1/7.2/7.3, SLES 12-SP1/12-SP2)
   sudo httpd2 -k restart        (for SLES 12)
```
	

####2.2) Verify the installed Zabbix server version with the following command:
```shell
   zabbix_server -V
```
####2.3) After starting Zabbix server, direct your Web browser to the Zabbix Console by using following URL:
```shell
   http://<HOST_IP>:<PORT>/zabbix    (for Ubuntu 16.04/16.10)
   http://<HOST_IP>:<PORT>           (for RHEL 7.1/7.2/7.3, SLES 12,12-SP1,12-SP2)
```
_**Note:**_ Configure DB Connection entering Database name, User, Password created in Section 1.8.  
_**Note:**_ Change `Database host` from `localhost` to `127.0.0.1` if you have got the error `Error connecting to database: No such file or directory ` . (for SLES 12-SP1/12-SP2)

####2.4) Login to Zabbix using below default credentials.
* User : Admin
* Password : zabbix

	 
#### Reference:
https://www.zabbix.com/documentation/3.2/manual/installation/
