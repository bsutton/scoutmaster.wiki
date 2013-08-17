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

Create an apache configuration for scoutmaster

