Welcome to the leetup wiki!

Storing dbdiagram.io DBML code that generates the database diagram here:
```
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

Table Users {
--
id integer [primary key]
username string
firstName string
lastName string
email string
password string
createdAt date
updatedAt date
}
 
Table Groups {
id integer [primary key]
organizerId integer
name string
about string
type enum
private boolean
city string
state string
createdAt date
updatedAt date
}
 
Table Images {
id integer [primary key]
url string
preview boolean
imageableId integer
imageable_type enum
createdAt date
updatedAt date
}
 
Table GroupVenues {
id integer [primary key]
groupId integer
venueId integer
createdAt date
updatedAt date
}
 
Table Venues {
id integer [primary key]
address string
city string
state string
lat decimal
long decimal
createdAt date
updatedAt date
}
 
Table GroupMembers {
memberId integer [primary key]
groupId integer
userId integer
status enum
createdAt date
updatedAt date
}
 
Table Events {
id integer [primary key]
groupId integer
venueId integer
name string
description string
type enum
capacity integer
price decimal
startDate date
endDate date
createdAt date
updatedAt date
}
 
Table EventAttendees {
id integer [primary key]
eventId integer
userId integer
status enum
createdAt date
updatedAt date
}

Ref: Groups.id < Images.imageableId

Ref: Users.id < GroupMembers.userId

Ref: Groups.id < GroupMembers.groupId

Ref: Groups.id < Events.groupId

Ref: Groups.id < GroupVenues.groupId

Ref: Venues.id < GroupVenues.venueId

Ref: Venues.id < Events.venueId

Ref: Users.id < EventAttendees.userId

Ref: Events.id < EventAttendees.eventId

Ref: Events.id < Images.imageableId
```