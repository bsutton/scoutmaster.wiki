Once you you have Installed all the base requirements to run scoutmaster you need to install one or more instances of scoutmaster on your server.
If you are just running scoutmaster for you own group then you only need a single instance. If you are managing scoutmaster on behalf of multiple groups then you will want to install an instance of scoutmaster for each group.
Tomcat allows multiple instances of Scoutmaster to be created within a single instance of tomcat.

The follow describes setting up an instance and then each subsequent instance.
Broadly the following steps are required to setup and instance:
1. Choose an instance name.
2. Choose and create a FQDN for the new instance
3. Create an new database
4. Shutdown mysql (this is important!)
5. Create an new server in apache
6. Update server.xml to create a new JNDI resource which points at the above database.
8. Copy the scoutmaster war into tomcat using the desired instance name
9. Update the context.xml to point to the new global JNDI resource
9. Start Mysql service
10. restart tomcat

You should now be able to access your new Scoutmaster instance.

Now in detail.
1. Choose an instance name
Start by choosing an instance name. The instance name would normally be the Scout group name. e.g. heidelberg. The instance name should have no spaces and only contain alphabetical characters.

2. Choose and create a FQDN for the new instance
There are two ways you can access an instance. If you already have a FQDN for your server then you can hang multiple instances off that one domain name. This is generally the easiest way to configure multiple instances and this guide will follow that approach. If you are familiar with apache and have access to a DNS server then you can create a unique FQDN for each instance. 
If you are sharing a single FQDN between multiple instances then Tomcat uses a 'context' name to control access to a specific instance. For example if your FQDN is scoutmaster.org.au and your instance name is 'heidelberg' then you can access the heidelberg instance by typing in the URL http://scoutmaster.org.au/heidelberg

1. Create a new database
Login to the mysql client
`mysql -u <user> -p `

From the mysql cli create 




the 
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
