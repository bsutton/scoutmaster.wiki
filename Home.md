CRM for running a local Scout Group

Scoutmaster is design to allow a local Group Leader, Group Council and the Group Committee to easily manage a Scout or Girl Guides Group.

##  Free Hosting
Scoutmaster is now offering free hosting to Scout and Girl Guide Groups.

You can now sign up at: 
https://scoutmaster.heidelbergscouts.org.au

Its free and no strings attached.


Scoutmaster is NOT a tool to publish a web site, you can use the likes of Drupal to do that.

Scoutmaster is squarely focused on management activities within a Scout or Girl Guides Group.

We need your help in making Scoutmaster great.

Scoutmaster is built using the following technologies:
* Eclipse Juno
* Java 7
* Tomcat 7
* Vaadin 7
* EclipseLink (ORM)
* bean validation
* MySQL 5.5.31
* Liquibase - schema management
* JasperReports (final decision pending).

Contributing
If you want to get involved clone the repo and start hacking.

You should read the [Contributing](wiki/Contributing) page for details on the standards for commit code.

Things to remember:
The aim of Scoutmaster is to build a simple to use interface that NON-TECHNICAL end users can utilize.
We expect Scoutmaster to be used by every individual in a group from the Group Leader down to Youth Members and Parents. Many of these users will be highly non-technical and will receive little or no training, so simplicity is essential.

At this point I see the road map as follows:

# Version 1.0
* (complete) Allow the creation of a Contact database that holds member, leader, volunteer and prospect information. 
* (complete) Provide email/sms tools to allow a leader to simply and easily communicate with their Patrol and the Patrol's parents. The aim is to allow a leader to send to a group of users. The intent is to use a flexible 'tag' system that allows a member to have multiple tags and then for a leader to select a tag or set of tags to send an email and/or sms message. 
* (complete) Log activities (such as sending an email or sms)
* Schedule the transmission of email/sms messages
* (complete) Create and publish event activities as a calendar including meeting times and places.
* Track households and relationships with contacts within the household.
* (complete) provide a method to bulk import contacts from a CSV file

Details: [Version 1.0 details](wiki/version 1.0)

# version 1.5
Create a mobile interface using vaadin touch with the following features
* search contacts by name or tag
* send our sms one or a group of contacts
* tap to dial a contract
*tap to launch navigation from a contacts address
* add new contact


# Version 2.0
* Track membership and activity payments, including raising invoices, credit notes and receipts.
* Create events and invite participants to those events.
* Track youth member badge progress

# Version 3.0
* Provide a tablet based interface to allow attendance records to be kept and for simple access to a member's badge progress.