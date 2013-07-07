To install scoutmaster under ubuntu you need to install the following packages:
You need to start by downloading eclipse from:
http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplerr

Select the 32 bit or 64 bit version as appropriate for you dev environment.

From within eclipse open the Server view. 

Select the Apache Tomcat 7 runtime.
Let eclipse download and install Tomcat for you.

sudo apt-get install mysql

Database

You now need to create the scout master database.

mysql -u root -p

create database scoutmaster;

If you are looking to run the unit tests then you also need to create a second database.

create database scoutmastertest;

# deploy the war
