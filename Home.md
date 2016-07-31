Installation
1) Upload “savsoftquiz_v3.0”* folder on your server or hosting.
2) Call URL in browser http://YOUR_DOMAIN_NAME/savsoftquiz_v3.0/index.php/install/ 
3) Fill base url and database information click on 'Install Now' button
Installation completed!

Urgent: Change Master password in config file. Read more at configuration page

If it doesn't work for you then you can install it manually.

Manual Installation

1) Upload “savsoftquiz_v3.0*” folder on your server or hosting.
2) Create database and database user (assign all permisions). 
3) Import savsoftquiz_v3_0.sql file in to mysql database
4) Open sq_config.php file located at savsoftquiz_v3.0/application/config/
5) Fill all given variables.

$sq_base_url=''; 
Full path (url) to savsoft quiz folder. 
eg. if domain name is savsoftquiz.com and you uploaded the folder (savsoftquiz_v3.0)at root then base url will be http://savsoftquiz.com/savsoftquiz_v3.0/


$sq_hostname='localhost';
Database hostname 

$sq_dbname='';
Database name 

$sq_dbusername='root';
Database username 

$sq_dbpassword='';
Database password 

6) Rename the file Install.php (located at savsoftquiz_v3.0/application/controllers/ ) to Renamed_Install.php
7) Set 777 (writeable) permission to folders photo, xls, upload
8) Installation completed.
9) Call base url and default admin logins are:
Email: admin@example.com
Password: admin