Scoutmaster users JNDI to access the mysql database.

The reason was that we wanted to have the mysql username, password and db name outside of the war (for obvious security reasons).

The documentation on JNDI is not very helpful so these few notes may help.

JNDI is referenced from two locations in scoutmaster.

1) WEB-INF/classes/META-INF/persistence.xml
2) web.xml

#JPA
JPA uses the persistence.xml file to access the db. 
The persistence.xml contains a line:
    <non-jta-data-source>java:comp/env/jdbc/scoutmaster-ds</non-jta-data-source>

The key part of this entry is the data source name 'scoutmaster-ds'.

#liquibase
In web.xml 
    <context-param>
      <param-name>liquibase.datasource</param-name>
      <param-value>java:comp/env/jdbc/scoutmaster-ds</param-value>
    </context-param>

Again in the above the data source name is once again 'scoutmaster-ds'.

#context.xml
The above data source names link to the local context.xml at: 
/var/lib/tomcat7/webapps/scoutmaster/WEB-INF/classes/META-INF/context.xml

<?xml version="1.0" encoding="UTF-8"?>
<Context antiJARLocking="true" path="/scoutmaster">
    <ResourceLink name="jdbc/scoutmaster-ds" global="jdbc/scoutmaster-ds" type="javax.sql.DataSource" /> 
</Context>
Your can see from the above that context.xml has a name="jdbc/scoutmaster-ds".




