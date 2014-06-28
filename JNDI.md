Scoutmaster users JNDI to access the mysql database.

The reason was that we wanted to have the mysql username, password and db name outside of the war (for obvious security reasons).

The documentation on JNDI is not very helpful so these few notes may help.

JNDI is referenced from two locations in scoutmaster.

1) WEB-INF/classes/META-INF/persistence.xml

This used by virtually all of the database access code with the exception of liquibase.

2) au.org.scoutmaster.application.ContextListener.java
This is used by liquibase as it needs direct (jdbc) access to the database and hence can't use JPA. Liquibase is solely responsible for database upgrades. Liquibase runs each time scoutmaster is started and checks that the database has been fully upgraded before letting scoutmaster start.

#Assumptions:

Tomcat is installed at: /var/lib/tomcat8

Your webapp name is: scoutmaster

## Configuration files
The configuration required to enable the above to access the scoutmaster database via JNDI are:

#context.xml
The 'name' attribute in the ResourceLink must match jndi resource referenced in persistence.xml and ContextListener.java but with the jndi prefix removed.

e.g. If persistence.xml contains 'java:comp/env/jdbc/scoutmaster-ds'
Then the 'name' attribute in context.xml ResourceLink must be 'jdbc/scoutmaster-ds'.

    /var/lib/tomcat8/webapps/scoutmaster/META-INF/context.xml

    <?xml version="1.0" encoding="UTF-8"?>
    <Context antiJARLocking="true" path="/scoutmaster">
        <ResourceLink name="jdbc/scoutmaster-ds" global="jdbc/default-ds" type="javax.sql.DataSource" /> 
    </Context>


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


#JPA
JPA uses the persistence.xml file to access the db. 
The persistence.xml contains a line:

    <non-jta-data-source>java:comp/env/jdbc/scoutmaster-ds</non-jta-data-source>

The key part of this entry is the data source name 'scoutmaster-ds'.

#liquibase

private static final String JNDI_SCOUTMASTER_DS = "java:comp/env/jdbc/scoutmaster-ds";

Firstly a brief explanation of the process that JNDI uses to find your database credentials.
Our liquibase initialisation java code does a context lookup on "java:comp/env/jdbc/scoutmaster-ds". This causes tomcat to search for our webapp's local context.xml file (</var/lib/tomcat8/webapps/scoutmaster/META-INF/context.xml).

Our context.xml file contains a ResourceLink with an attribute of name="jdbc/scoutmaster-ds". As you can see from above by stripping the jndi prefix of "java:comp/env" you get left with an exact match. So tomcat selects the matching ResoureLink (name="jdbc/scoutmaster-ds").

Our ResoureLink then has a attribute 'global="jdbc/default-ds"'. This tells jndi that the database details are defined as a GlobalNamingResource. GlobalNamingResources are located in server.xml (in tomcat's 'conf' directory (/var/lib/tomcat8/conf). 

So jndi does a lookup in server.xml for the GlobalNamingResources named 'jdbc/default-ds'. At this point jndi has the database connection details and we are good to go.

Again in the above the data source name is once again 'scoutmaster-ds'.


I'm still having some problems with this working correctly. From what I can tell at deployment time the file context.xml is copied to the  tomcat conf 'engine' directory.
In our case the engine is Catalina and our webapp is running on localhost so the engine directory is:
/var/lib/tomcat8/conf/Catalina/localhost
When copying context.xml to the engine directory it is renamed to scoutmaster.xml (the webapp name).

In your development environment you will probably need to create the above scoutmaster.xml file yourself.



Your can see from the above that context.xml has a name="jdbc/scoutmaster-ds". which is the name that the liquibase and persistence.xml settings are referring to.

#running multiple scoutmaster instances
Running multiple scoutmaster instances is actually fairly easy. You need to deploy multiple copies of the scoutmaster.war (each war file must have a different name) and then you need to create an individual Resource in the server.xml file as above. Each resource needs to point to a different schema.
You then need to configure the context.xml file to point to the appropriate Resource in server.xml.






