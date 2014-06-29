Scoutmaster users JNDI to access the mysql database.

The reason that JNDI is was used is that we wanted to have the mysql username, password and db name outside of the war (for obvious security reasons).

The documentation on JNDI is not very helpful so these few notes may help.

JNDI is referenced from two locations in scoutmaster.

1) WEB-INF/classes/META-INF/persistence.xml

This used by all of the database access code with the exception of liquibase.

2) au.org.scoutmaster.application.ContextListener.java

This is used by liquibase as it needs direct (jdbc) access to the database and hence can't use JPA. Liquibase is solely responsible for database upgrades. Liquibase runs each time scoutmaster is started and checks that the database has been fully upgraded before letting scoutmaster start.

##Assumptions:

Tomcat is installed at: /var/lib/tomcat8

Your webapp name is: scoutmaster

# Configuration files
The configuration files required to enable liquibase and JPA to access the scoutmaster database via JNDI are:

##context.xml

Location: /var/lib/tomcat8/webapps/scoutmaster/META-INF/context.xml
>     
**Note:** When the war is installed, tomcat copies the context.xml file to:

/var/lib/tomcat8/conf/Catalina/localhost/scoutmaster.xml

At runtime tomcat uses the copied version (.../scoutmaster.xml) not context.xml.

The context.xml file contains a ResourceLink.

The 'name' attribute of the ResourceLink must match the jndi resource referenced in persistence.xml and ContextListener.java but with the jndi prefix removed.

e.g. If persistence.xml contains **'java:comp/env/jdbc/scoutmaster-ds'** then the 'name' attribute in the context.xml ResourceLink must be **'jdbc/scoutmaster-ds'**.

    <?xml version="1.0" encoding="UTF-8"?>
    	<Context antiJARLocking="true" path="/scoutmaster">
    		<ResourceLink name="jdbc/scoutmaster-ds" global="jdbc/default-ds" type="javax.sql.DataSource" /> 
    	</Context>`


The ResourceLink purely exists to point JNDI at the GlobalNamingResource located in server.xml.
The 'global' attribute provides the name of the GlobalNamingResource found in server.xml.

##server.xml
The server.xml has a section GlobalNamingResource which has the actual JNDI Resource definition:

##GlobalNamingResource
The 'name' attribute of the GlobalNamingResource must match the 'global' attribute from the above context.xml.

      <Resource auth="Container" 
                 name="jdbc/default-ds" 
                 driverClassName="com.mysql.jdbc.Driver" 
                 maxActive="40" maxIdle="4" 
                 username="<dbusername>"
                 password="<dbpassword>" 
                 type="javax.sql.DataSource" 
                 url="jdbc:mysql://localhost/<dbname>?sessionVariables=storage_engine=InnoDB" 
                 />

The entries `<dbusername> <dbpassword> <dbname>` are place holders in the above example. They need to be replaced with the actual database username, password and schema name.


#JPA
JPA, which is used throughout scoutmaster to access the database, uses the persistence.xml (/var/lib/tomcat8/webapps/scoutmaster/WEB-INF/classes/META-INF/persistence.xml)  file to access the db. 

The persistence.xml contains a line:
>     <non-jta-data-source>java:comp/env/jdbc/scoutmaster-ds</non-jta-data-source>

The key part of this entry is the data source name 'jdbc/scoutmaster-ds'.

This must match the 'name' attribute of the ResourceLink in the file context.xml.

#liquibase

Liquibase's job is to ensure that the database schema is up to date. Each time scoutmaster is ran, liquibase is used to check the database's version and if necessary will perform a database upgrade before scoutmaster is allowed to run.
Liquibase needs direct jdbc access to the database and as such cannot use JPA. The result is that Liquibase needs to do its own JNDI lookup. This is done via `au.org.scoutmaster.application.ContextListener.java`.

    private static final String JNDI_SCOUTMASTER_DS = "java:comp/env/jdbc/scoutmaster-ds";

The key part of this entry is the data source name 'jdbc/scoutmaster-ds'.

This must match the 'name' attribute of the ResourceLink in the file context.xml.

## Understanding JNDI lookup
Firstly a brief explanation of the process that JNDI uses to find your database credentials.
Our liquibase initialisation code does a context lookup on **"java:comp/env/jdbc/scoutmaster-ds"**. This causes tomcat to search for our webapp's local context.xml file 
/var/lib/tomcat8/webapps/scoutmaster/META-INF/context.xml.

You need to remember that when you deploy your war the context.xml is copied to /var/lib/tomcat8/conf/Catalina/localohst/scoutmaster.xml and it is the scoutmaster.xml file that tomcat actually uses at runtime.

Our context.xml file contains a ResourceLink with an attribute of name="jdbc/scoutmaster-ds". If you strip "java:comp/env/" from the above "java:comp/env/jdbc/scoutmaster-ds" you get left with an exact match. So tomcat selects the matching ResoureLink (name="jdbc/scoutmaster-ds") in context.xml.

Our ResoureLink then has a attribute 'global="jdbc/default-ds"'. This tells jndi that the database details are defined as a GlobalNamingResource. GlobalNamingResources are located in server.xml (in tomcat's 'conf' directory (/var/lib/tomcat8/conf). 

So jndi does a lookup in server.xml for the GlobalNamingResource named 'jdbc/default-ds'. At this point jndi has the database connection details and we are good to go.

##Development environment
Setting up your development environment is a little bit different.

I'm still having some problems with this working correctly. From what I can tell at deployment time the file context.xml is copied to the  tomcat conf 'engine' directory.
In our case the engine is Catalina and our webapp is running on localhost so the engine directory is:
/var/lib/tomcat8/conf/Catalina/localhost
When copying context.xml to the engine directory it is renamed to scoutmaster.xml (the webapp name).

In your development environment you will probably need to create the above scoutmaster.xml file yourself.

Your can see from the above that context.xml has a name="jdbc/scoutmaster-ds". which is the name that the liquibase and persistence.xml settings are referring to.

#running multiple scoutmaster instances
Running multiple scoutmaster instances is actually fairly easy. You need to deploy multiple copies of the scoutmaster.war (each war file must have a different name) and then you need to create an individual Resource in the GlobalNamingResource section of server.xml file as above. Each resource needs to point to a different schema.

Finally you need to change the context.xml file (or actually its copy that is made in .../Catalina/locahlohost) to point to the appropriate Resource in server.xml.
This is where tomcat's copying of context.xml to the ../Catalina/locahost directory makes sense. As stated above each copy of the scoutmaster war that you make must be given a unique name. That unique name used used when creating the webapp directory for the war to be deployed into as well as being used as the name of the copy of context.xml that is placed in .../Catalina/localhost.
So if you have a war called scoutmaster.war you will get:

    .../webapps/scoutmaster
    .../Catalina/localhost/scoutmaster.xml

If you have a second war (copy of scoutmaster.war) called scoutmastertest.war then you will get:

    .../webapps/scoutmastertest
    .../Catalina/localhost/scoutmastertest.xml

So in the above scenario post deployment of the war file you need to update .../Catalina/localhost/scoutmastertest.xml
to contain something like:

    <?xml version="1.0" encoding="UTF-8"?>
    	<Context antiJARLocking="true" path="/scoutmaster">
    		<ResourceLink name="jdbc/scoutmaster-ds" global="jdbc/test-ds" type="javax.sql.DataSource" /> 
    </Context>

You then need a second Resource entry in the GlobalNameResource section of server.xml which should look something like:

     <Resource auth="Container" 
                 name="jdbc/test-ds" 
                 driverClassName="com.mysql.jdbc.Driver" 
                 maxActive="40" maxIdle="4" 
                 username="<dbusername>"
                 password="<dbpassword>" 
                 type="javax.sql.DataSource" 
                 url="jdbc:mysql://localhost/scoutmastertest?sessionVariables=storage_engine=InnoDB" 
                 />


The above assumes that the mysql schema name is 'scoutmastertest'.

## diagnosing errors
[ContextListener] javax.naming.NameNotFoundException: Name [jdbc/default-ds] is not bound in this Context. Unable to find [jdbc].

If you get a 'NameNotFoundException' with a Name of [jdbc/default-ds] then tomcat can't find the GlobalNamingResource in server.xml. Check that you have created the resource and that its name attribute is: jdbc/default-ds

e.g.
    
    /var/lib/tomcat8/conf/server.xml

should contain

    <GlobalNamingResource>
    ....
         <Resource auth="Container" 
                     name="jdbc/default-ds" 
                     driverClassName="com.mysql.jdbc.Driver" 
                     maxActive="40" maxIdle="4" 
                     username="<dbusername>"
                     password="<dbpassword>" 
                     type="javax.sql.DataSource" 
                     url="jdbc:mysql://localhost/<dbname>?sessionVariables=storage_engine=InnoDB" 
                     />

Brett was here.





