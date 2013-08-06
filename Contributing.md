It would probably be a good idea to drop me a line so we can co-ordinate our efforts.

# Tooling:
* Eclipse Juno
* Java 7
* Tomcat 7
* Vaadin 7
* EclipseLink (ORM)
* MySQL 5.5.31
* Liquibase - schema management
* JasperReports (final decision pending).
* Log4j

# Code formatting

Before any code is submitted to the project it should be formatted using the attached Eclipse formatting configuration:
To load the formatter into eclipse:

Select Window | Preferences | Java | Code Style | Formatter

Then click the Import... button and select the above file.

You can now format your code to the accepted standard by typing ctrl-f within an eclipse editor page.

# Committing
When committing code it MUST be free of any warnings 

TODO: detail the warning levels to be set in eclipse)

# Debugging
To debug/run Scoutmaster you need to setup a Maven goal in eclipse. The required goal is: tomcat:run
Once tomcat is running you can access the website with the following url:
http://localhost:8080/scoutmaster/

liquibase

we are using liquibase to manage database upgrades. each time the application starts liquibase runs and checks the databases version and if necessary runs the required up grade scripts.
upgrade scripts are written in xml and are stored in the src/main/resource/liquibase directory. each new version must be stored in its own file with a reverence added to the master file. 

#entities
for each database table you need to create an entity

