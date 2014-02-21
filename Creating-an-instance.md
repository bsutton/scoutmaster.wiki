Once you you have Installed all the base requirements to run scoutmaster you need to install one or more instances of scoutmaster on your server.
If you are just running scoutmaster for you own group then you only need a single instance. If you are managing scoutmaster on behalf of multiple groups then you will want to install an instance of scoutmaster for each group.
Tomcat allows multiple instances of Scoutmaster to be created within a single instance of tomcat.

The follow describes setting up an instance and then each subsequent instance.
Broadly the following steps are required to setup and instance:

1. Choose an instance name.
2. Choose and create a FQDN for the new instance
3. Configure Apache
4. Create an new database
5. Shutdown mysql (this is important!)
6. Update server.xml to create a new JNDI resource which points at the above database.
8. Copy the scoutmaster war into tomcat using the desired instance name
9. Update the context.xml to point to the new global JNDI resource
9. Start Mysql service
10. restart tomcat

You should now be able to access your new Scoutmaster instance.

Now in detail.

# Choose an instance name
Start by choosing an instance name. The instance name would normally be the Scout group name. e.g. heidelberg. The instance name should have no spaces and only contain alphabetical characters.

# Choose and create a FQDN for the new instance
There are two ways you can access an instance. If you already have a FQDN for your server then you can hang multiple instances off that one domain name. This is generally the easiest way to configure multiple instances and this guide will follow that approach. If you are familiar with apache and have access to a DNS server then you can create a unique FQDN for each instance. 
If you are sharing a single FQDN between multiple instances then Tomcat uses a 'context' name to control access to a specific instance. For example if your FQDN is scoutmaster.org.au and your instance name is 'heidelberg' then you can access the heidelberg instance by typing in the URL http://scoutmaster.org.au/heidelberg

# Configure Apache
Edit the Apache configuration file in /etc/apache/sites-enabled using your instance name.

In this example we use: 
FQDN: www.scoutmaster.org.au
Instance name: mysite
If your instance name is 'mysite' then the file should be called 'mysite'.
The contents of the mysite file should be as follows:

```
<!-- This first Virtual host just forces all request to use HTTPS -->
<VirtualHost *:80>
        ServerAdmin youremail@address.com.au
        ServerName www.scoutmaster.org.au
        <IfModule mod_rewrite.c>
            # Redirect request to SSL port.
            RewriteEngine on
            RewriteCond %{HTTPS} off
            RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI}
        </IfModule>
</VirtualHost>

<VirtualHost *:443>
        ServerAdmin youremail@address.com.au
        ServerName www.scoutmaster.org.au
    SSLEngine On

    <!-- As we are using SSL you need an SSL cert. For this example we use a snake oil cert -->
    SSLCertificateFile /etc/ssl/certs/ssl-cert-snakeoil.pem
    SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key

    <!-- The path to your scoutmaster instance -->
    DocumentRoot /var/lib/tomcat7/webapps/mysite
    <Directory />
        Options FollowSymLinks
        AllowOverride None
    </Directory>
    <Directory /var/lib/tomcat7/webapps/mysite/>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride None
        Order allow,deny
        allow from all
    </Directory>

    ErrorLog /var/log/apache2/error.log

    # Possible values include: debug, info, notice, warn, error, crit,
    # alert, emerg.
    LogLevel warn

    CustomLog /var/log/apache2/access.log combined

    ProxyRequests Off
    ProxyPreserveHost On
    # There is a bug in the apache ajp implementation which means that websockets
    # don't work with ajp so we are reverting to http
    #ProxyPassReverse /scoutmaster ajp://127.0.0.1:8009/mysite
    #ProxyPass /scoutmaster ajp://127.0.0.1:8009/mysite
    ProxyPassReverse /scoutmaster http://127.0.0.1:8080/mysite
    ProxyPass /scoutmaster http://127.0.0.1:8080/mysite
    <Location />
        Order Allow,Deny
        Allow from AlL
    </Location>
    RewriteEngine On
    RewriteRule ^$   /mysite/ [R]
    RewriteRule ^/$  /mysite/ [R]
</VirtualHost>
```
#  Create a new database

Login to the mysql client

`mysql -u <user> -p `

From the mysql cli create a new database using your choosen instance name:

`create database mysite;`

Now create an account so the site has access to the new database.

`CREATE USER '<user>'@'127.0.0.1' IDENTIFIED BY '<password>';`

Now give the new user access to the new database:

`grant all on mysite.* to '<user>'@'127.0.0.1';`


Finally flush the mysql privileges so the changes to immediate affect.

`flush privileges;`

# Shutdown mysql (this is important!)

`sudo service mysql stop`

# Update server.xml 
Update server.xml to create a new JNDI resource which points at the above database.
Edit tomcat's server.xml file to create a new JNDI resource that points at the new created mysql database

`vi /var/lib/tomcat7/conf/server.xml`

Find the tag `<GlobalNamingResources>`
Add a `<Resource>` tag within the GlobalNamingResources tag similar to:

```
     <Resource auth="Container" 
                name="jdbc/< the instance name you choose above >-ds" 
                username="<the mysql username you created above>"
                password="<the mysql password you choose above>"
                type="javax.sql.DataSource" 
                url="jdbc:mysql://localhost/<the database name you choose abve>?sessionVariables=storage_engine=InnoDB" 
                driverClassName="com.mysql.jdbc.Driver" 
                maxActive="40" maxIdle="4"  minIdle="4" maxWait="10000"
                validationQuery="SELECT 2"
                timeBetweenEvictionRunsMillis="100000"
                testWhileIdle="true"
                removeAbandoned="true"
                logAbandoned="true"
                poolPreparedStatements="true"
                />
```


# Enable JNDI

As we are using a global JNDI resource tomcat needs access to the mysql jar so copy it from the (now expanded) scoutmaster war by:
cp /var/lib/tomcat7/webapps/scoutmaster/WEB-INF/lib/mysql-connector-java-5.1.21.jar /usr/share/tomcat7/lib

#Restart tomcat
    sudo service tomcat7 restart

#Restart Apache
    sudo service apache2 restart
#Login
You should now be able to login to scoutmaster at:

https://<hostname>

Scoutmaster ships with a default admin account:
username: admin
password: admin

As soon as you login for the first time you will be forced to change the admin password.
We recommend that you create a user account under your own name for future administration.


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



