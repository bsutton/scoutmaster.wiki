This page provides additional details on what we are trying to achieve in 1.0.
Aim:
release a war file ready to be deployed to a tomcat 7 instance. War will self extract and create the necessary schema ready to run the application. (security issue here, where to get the db u/p from?)

# Thoughts on layout
A big part of the first release is setting up the basic application framework. This has been done using the Vaadin NavigationUI component which allows us to create a menubar which switches between views. Views will be used to display major components such as the Contact list.
One objective of the layout is to use the fact that modern screens use a 16:9 ratio and as such are quite wide. The layout of components should take advantage of these wide screens whilst providing a degree of resizing to handle small screens. The UI should fill the browser window not leave white bars down either side of the browser window. 
We need a robust security model as often Scout Leaders are storing sensitive information about youth, (e.g. a Custody order on the child that says a particular parent is not allow to be within 100m of the child).

# Contact management (complete)
Allow the creation of a Contact database that hold member, leader, volunteer and prospect information.

# Notes (complete)
Allow notes to be recorded against a contact.
Ideally we want to expose this under a tabbed panel at the base of the contact edit/view panel.
The user should be presented with a list of notes with the following fields in the list:
* creation date/time
* username
* subject

Notes which are marked as private should not be visible in the list of notes unless the user has access to a private note. See the wiki page on security for thoughts on how we restrict access to information.

The notes details area should display
* Subject 
* Details
* Private


# Households (relationship tracking is complete)
Track households and relationships with contacts within the household.

Each Contact may optionally belong to a Household. Members would normally be associated with a household where as third parties may not be.
A Household allows us to track the relationship between a youth member and their family.
There is a question as to whether we should allow a member to belong to muliple households to reflect split families or do we just hold all of the disparate members within one household and record different address' on each individual contact if they do not live in the household.

# Relationships (complete sans households)
Relationships map contacts to a household and to each other.
Relationships are displayed under a tab on the contact page as well as under a tab on the household page.
The system will support an extensible set of relationships. The following have been identified for inclusion in the base system:
* Case Coordinator of - Case Coordinator
* Parent of - Child of
* Gardian of - Ward of
* Sibling of - Sibling of
* Grandparent of - Grandchild of
* Head of Household for - Head of Household is
* Household Member of - Household Member is
* Step Parent of - Step Child of
* Spouse of - Spouse of
* Within our catchment - In our catchment (used for tracking schools)

# Email/SMS broadcasts (complete)
Provide email/sms tools to allow a leader to simply and easily communicate with their Patrol and the Patrol's parents. The aim is to allow a leader to send to a group of Contacts. The intent is to use a flexible 'tag' system that allows a member to have multiple tags and then for a leader to select a tag or set of tags to send an email and/or sms message.
The contact will have a set of flags indicating their preferred method of receiving communications.

# Scheduling
A leader should be able to Schedule the transmission of email/sms messages. e.g. 1 day before an event takes place.

# Schools
Have the ability to track schools within the Group's catchment area (schools within easy driving distance).


# Activity Logging (complete)
    Log activities (such as sending an email or sms)

# Event calendar (complete)

    Create and publish event activities as a calendar including meeting times and places.

# Raffle Management (in progress)
