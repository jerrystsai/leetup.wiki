Welcome to the leetup wiki!

Storing dbdiagram.io DBML code that generates the database diagram here:
```
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table Users {
  id integer [primary key]
  username string
  first_name string
  last_name string
  email string
  password string
  created_at date
  updated_at date
}

Table Groups {
  id integer [primary key]
  organizer_id integer
  name string
  about string
  type enum
  private boolean
  city string
  state string
  created_at date
  updated_at date
}

Table Images {
  id integer [primary key]
  url string
  preview boolean
  imageable_id integer
  imageable_type enum
  created_at date
  updated_at date
}

Table GroupVenues {
  id integer [primary key]
  group_id integer
  venue_id integer 
  created_at date
  updated_at date
}

Table Venues {
  id integer [primary key]
  address string
  city string
  state string
  lat decimal
  long decimal
  created_at date
  updated_at date
}

Table GroupMembers {
  member_id integer [primary key]
  group_id integer
  user_id integer
  status enum
  created_at date
  updated_at date
}

Table Events {
  id integer [primary key]
  group_id integer
  venue_id integer
  name string
  description string
  type enum
  capacity integer
  price decimal
  start_date date
  end_date date
  created_at date
  updated_at date
}

Table EventAttendees {
  id integer [primary key]
  event_id integer
  user_id integer
  status enum
  created_at date
  updated_at date
}

Ref: Groups.id < Images.imageable_id

Ref: Users.id < GroupMembers.user_id

Ref: Groups.id < GroupMembers.group_id

Ref: Groups.id < Events.group_id

Ref: Groups.id < GroupVenues.group_id

Ref: Venues.id < GroupVenues.venue_id

Ref: Venues.id < Events.venue_id

Ref: Users.id < EventAttendees.user_id

Ref: Events.id < EventAttendees.event_id

Ref: Events.id < Images.imageable_id
```