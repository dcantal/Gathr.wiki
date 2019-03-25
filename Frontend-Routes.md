## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  +  If signed **out**
     + `VideoBanner`
     + `NearbyEventsCarousel`
       + `EventIndexItem`
     + `CategoriesIndex`
       + `CategoriesIndexItem`
  +  If signed **in**
     + `Find`
     + `EventIndex`
       + `EventIndexItem`
     + `Calendar`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/groups`
  + `GroupIndex`
    + `GroupIndexItem`
+ `/groups/new`
  + `GroupForm`
+ `/groups/edit`
  + `GroupForm`
+ `/groups/:groupId`
  + `GroupShow`
    + `Calendar`
    + `EventIndexItem`
+ `/:groupId/events`
  + `EventIndex`
    + `EventIndexItem`
+ `/:groupId/events/:eventId`
  + `EventShow`
+ `/:groupId/events/new`
  + `EventForm`
+ `/:groupId/events/edit`
  + `EventForm`
+ `/users/:userId`
  + `ProfileComponent`
  + `GroupIndex`
    + `GroupIndexItem`
  + `EventIndex`
    + `EventIndexItem`