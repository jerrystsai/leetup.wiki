Welcome to the leetup wiki!

Storing dbdiagram.io DBML code that generates the database diagram here:
```
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table Users {
  id integer [primary key]
  username varchar
  first_name varchar
  last_name varchar
  email varchar
  password varchar
  created_at timestamp
  updated_at timestamp
}

Table Groups {
  id integer [primary key]
  organizer_id integer
  name varchar
  about varchar
  type venum
  private boolean
  city varchar
  state varchar
  created_at timestamp
  updated_at timestamp
}

Table Images {
  id integer [primary key]
  url varchar
  preview boolean
  imageable_id integer
  imageable_type enum
  created_at timestamp
  updated_at timestamp
}

Table GroupVenues {
  id integer [primary key]
  group_id integer
  venue_id integer 
  created_at timestamp
  updated_at timestamp
}

Table Venues {
  id integer [primary key]
  address varchar
  city varchar
  state varchar
  lat decimal
  long decimal
  created_at timestamp
  updated_at timestamp
}

Table GroupMembers {
  member_id integer [primary key]
  group_id integer
  user_id integer
  status enum
  created_at timestamp
  updated_at timestamp
}

Table Events {
  id integer [primary key]
  group_id integer
  venue_id integer
  name varchar
  description varchar
  type enum
  capacity integer
  price decimal
  start_date timestamp
  end_date timestamp
  created_at timestamp
  updated_at timestamp
}

Table EventAttendees {
  id integer [primary key]
  event_id integer
  user_id integer
  status enum
  created_at timestamp
  updated_at timestamp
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