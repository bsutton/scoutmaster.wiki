This page describes how to deploy scoutmaster to a Ubuntu server

Start by selecting a database username and password. We will use these in the rest of the document.
The database username will be referenced as <dbusername> and the password as <dbpassword>

#install tomcat7

    sudo apt-get install tomcat7 tomcat7-admin

#Install mysql

    sudo apt-get install mysql-server

#create a database
Start the mysql cli and create a database for scoutmaster

    mysql -u root -p
    create database scoutmaster;

Whilst in the mysql command line create a new user for tomcat to access the db:

    CREATE USER '<dbusername>'@'localhost' IDENTIFIED BY '<dbpassword>';

Now grant the users unlimited access to the scoutmaster db.

    grant all on scoutmaster.* to `<dbusername>`@`localhost`;
    flush privileges;

#install apache 2

    sudo apt-get install apache2

#Enable the apache proxy
    sudo a2enmod proxy proxy_ajp

#Configure apache
Create an apache configuration for scoutmaster

vi /etc/apache2/sites-available/scoutmaster

    #Start by disabling HTTP access as we have individuals private data.
    <VirtualHost *:80>
        <IfModule mod_rewrite.c>
            # Redirect request to SSL port.
            RewriteEngine on
            RewriteCond %{HTTPS} off
            RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI}
        </IfModule>
    </VirtualHost>

    <VirtualHost *:443>
    SSLEngine On
    SSLCertificateFile /etc/ssl/certs/ssl-cert-snakeoil.pem
    SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key
    #SSLCertificateChainFile %%ssl_certificate_chain_file%%

    ServerAdmin support@yourdomain.com

    DocumentRoot /var/lib/tomcat7/webapps/scoutmaster
    <Directory />
        Options FollowSymLinks
        AllowOverride None
    </Directory>
    <Directory /var/lib/tomcat7/webapps/scoutmaster/>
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
    #ProxyPassReverse /scoutmaster ajp://127.0.0.1:8009/scoutmaster
    #ProxyPass /scoutmaster ajp://127.0.0.1:8009/scoutmaster
    ProxyPassReverse /scoutmaster http://127.0.0.1:8080/scoutmaster
    ProxyPass /scoutmaster http://127.0.0.1:8080/scoutmaster
    
    RewriteEngine On
        RewriteRule ^$          /scoutmaster/    [R]
        RewriteRule ^/$         /scoutmaster/    [R]
    <Location />
        Order Allow,Deny
        Allow from AlL
    </Location>
    </VirtualHost>


#Enable AJP

##Note: as above AJP currently doesn't support websockets so we have reverted to HTTP.

Enable AJP for tomcat
edit /var/lib/tomcat7/conf/server.xml and check AJP is enabled (about line 94).

You should see lines similar to:

    <!-- Define an AJP 1.3 Connector on port 8009 -->
    <!--
    <Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />
    -->
Change these to:

    <!-- Define an AJP 1.3 Connector on port 8009 -->
    <Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />

Copy the scoutmaster war file to tomcat web apps directory:

    sudo cp ~/scoutmaster.war /var/lib/tomcat7/webapps

#Configure JNDI
Scoutmaster use a JNDI database connector which needs to be configured:

edit /var/lib/tomcat7/conf/server.xml 
Search for the section 
     <GlobalNamingResources>

Now add the following lines:
Note: the eviction runs is important as after 8 hours idle mysql will terminated connections. The eviction runs keeps the connections fresh and stops mysql from terminating connections.
      <Resource auth="Container" 
                username="<dbusername>"
                password="<dbpassword>"
                name="jdbc/scoutmaster-ds" 
                driverClassName="com.mysql.jdbc.Driver" 
                maxActive="40" maxIdle="4"  minIdle="4" maxWait="10000"
                validationQuery="SELECT 2"
                timeBetweenEvictionRunsMillis="100000"
                testWhileIdle="true"
                removeAbandoned="true"
                logAbandoned="true"
                poolPreparedStatements="true"
                type="javax.sql.DataSource" 
                url="jdbc:mysql://localhost/scoutmaster?sessionVariables=storage_engine=InnoDB" 
                />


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



