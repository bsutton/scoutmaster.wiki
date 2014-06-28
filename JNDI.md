Scoutmaster users JNDI to access the mysql database.

The reason was that we wanted to have the mysql username, password and db name outside of the war (for obvious security reasons).

The documentation on JNDI is not very helpful so these few notes may help.

JNDI is referenced from two locations in scoutmaster.

1) WEB-INF/classes/META-INF/persistence.xml

2) au.org.scoutmaster.application.ContextListener.java

#JPA
JPA uses the persistence.xml file to access the db. 
The persistence.xml contains a line:

    <non-jta-data-source>java:comp/env/jdbc/scoutmaster-ds</non-jta-data-source>

The key part of this entry is the data source name 'scoutmaster-ds'.

#liquibase

private static final String JNDI_SCOUTMASTER_DS = "java:comp/env/jdbc/scoutmaster-ds";

Again in the above the data source name is once again 'scoutmaster-ds'.

#context.xml
The above data source names link to the local context.xml at: 

    /var/lib/tomcat8/webapps/scoutmaster/META-INF/context.xml

    <?xml version="1.0" encoding="UTF-8"?>
    <Context antiJARLocking="true" path="/scoutmaster">
        <ResourceLink name="jdbc/scoutmaster-ds" global="jdbc/default-ds" type="javax.sql.DataSource" /> 
    </Context>

I'm still having some problems with this working correctly. From what I can tell at deployment time this file is meant to be copied to the tomcat conf engine directory which looks like:
/var/lib/tomcat8/conf/Catalina/localhost/scoutmaster.xml

In your development enviornment you will probably need to create the above scoutmaster.xml file yourself.



Your can see from the above that context.xml has a name="jdbc/scoutmaster-ds". which is the name that the liquibase and persistence.xml settings are referring to.

The context.xml is a link to the actual JNDI resource which is defined in tomcat's server.xml in /var/lib/tomcat8/conf/server.xml

The 'global' attribute provides the name of the Global resource found in the server.xml.

#GlobalNamingResource
The server.xml has a section GlobalNamingResource which has the actual JNDI Resource definition:

     <Resource auth="Container" 
                driverClassName="com.mysql.jdbc.Driver" 
                maxActive="40" maxIdle="4" 
                name="jdbc/default-ds" 
                username="<dbusername>"
                password="<dbpassword>" 
                type="javax.sql.DataSource" 
                url="jdbc:mysql://localhost/<dbname>?sessionVariables=storage_engine=InnoDB" 
                />

The entries <dbusername> <dbpassword> <dbname> are place holders in the above example. The need to be replaced with the actual database username, password and schema name.

#running multiple scoutmaster instances
Running multiple scoutmaster instances is actually fairly easy. You need to deploy multiple copies of the scoutmaster.war (each war file must have a different name) and then you need to create an individual Resource in the server.xml file as above. Each resource needs to point to a different schema.
You then need to configure the context.xml file to point to the appropriate Resource in server.xml.






