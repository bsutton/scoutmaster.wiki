This page describes how to deploy scoutmaster to a Ubuntu server

Start by selecting a database username and password. We will use these in the rest of the document.
The database username will be referenced as <dbusername> and the password as <dbpassword>

#install tomcat7

    sudo apt-get install tomcat7 tomcat7-admin

#Install mysql

    sudo apt-get install mysql-server

#install apache 2

    sudo apt-get install apache2

#Enable the apache proxy
    sudo a2enmod proxy proxy_ajp


#Enable AJP

##Note: as above AJP currently doesn't support websockets so we have reverted to HTTP.
## For the moment you can skip this section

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

