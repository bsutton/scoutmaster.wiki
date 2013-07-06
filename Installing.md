To install scoutmaster under ubuntu you need to install the following packages:

sudo apt-get install tomcat7

sudo apt-get install mysql

Database
You now need to create the scout master database.
mysql -u root -p
create database scoutmaster;

# deploy the war
