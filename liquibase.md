# Creating a db from Entities

Note this is not something that would normally be done. This documentation is just for my sake during the early stages of development before a 1.0 release. Post 1.0 all schema changes need to be done via liquibase changesets.

You can generate a base changelog from the database by running:

mysql cli

`drop database scoutmaster;`

`create database scoutmaster;`


Disable ScoutMaster's au.org.scoutmaster.application.ContextListener class  in web.xml as it runs liquibase.

Edit the persistence.xml file
`META-INF/persistence.xml`

Change the eclipselink-ddl-generation to 'drop-and-create'

`<property name="eclipselink.ddl-generation" value="drop-and-create-tables" />`

Launch Scoutmaster and EclipseLink will regenerate the db from the Entities.

Shutdown scoutmaster

run maven	

`mvn org.liquibase:liquibase-maven-plugin:generateChangeLog`

Which will generate the following file:

`src/main/resources/liquibase/db.changelog-master.xml`

Copy the generated changed set into

`/src/main/resources/changeset.1.0.00`

revert the persistence.xml property

`<property name="eclipselink.ddl-generation" value="none" />`

Revert the ContextListener

mysql cli

`drop database scoutmaster;`

`create database scoutmaster;`

Start scoutmaster and it will populate the new schema using the liquibase changesets.

