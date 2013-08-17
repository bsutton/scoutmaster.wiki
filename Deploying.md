This page describes how to deploy scoutmaster to a Ununtu server

Start by installing tomcat

sudo apt-get install tomcat7 tomcat7-admin

Install mysql

sudo apt-get install mysql-server

Start the mysql cli and create a database for scoutmaster

mysql -u <username> -p
create database scoutmaster;

install apache 2
sudo apt-get install apache2

Create an apache configuration for scoutmaster using mod_jk

sudo apt-get install libapache2-mod-jk 


vi /etc/apache2/sites-available/scoutmaster

# Start by disabling HTTP access as we have individuals private data.
<VirtualHost *:80>
    <IfModule mod_rewrite.c>
        # Redirect request to SSL port.
        RewriteEngine on
        RewriteCond %{HTTPS} off
        RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI}
    </IfModule>
</VirtualHost>



