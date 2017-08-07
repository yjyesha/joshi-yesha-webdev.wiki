### Problem: 
Hungry,tired or plain bored to cook?There are times we just need to quickly find something to eat nearby.What if you were craving for a specific item or maybe you just want something surprisingly new?
### Solution: 
This project allows users to find nearby eat spots based on their location. 
The platform will make use of Yelp Fusion API to enlist eateries and filter search result according to user’s geographical location using a GEO-Location API.
Users can find and check in at eateries based on type of cuisine,dining,meal type etc. They can favourite, rate or share these Eateries. 
Eatery owners can maintain their Eateries,add specials,offers,post events and respond to feedback hereby interact with their customers.
(By extension it could offer a convenient IBM Watson Speech to Text API support to simple shout out the food craving and a bucket list to get notified about a Eatery you like and you are in the vicinity of)

### Website Users:

### **(Hungry) User**

1.Functionalities:
* Search for Eateries nearby
* Favourite Eateries
* Rate and favourite Eateries
* Follow other raters
* Check-in and share eatery by inviting  friends

2.Relationships:

with other users
* Follow other users
* Upvote ratings of other users

with domain objects
* Search for Eatery
* Check in at Eatery
* Rate and favourite Eatery

### Eatery owner
1.Functionalities:
* Update Eatery information
* Respond to user reviews
* Post pictures of the eatery,menu
* Post daily specials,fests,events

2.Relationships:

with users
* Respond to user ratings
* Report abuse

with domain objects
* Update information about Eatery
* Upload pictures of Eatery

### Administrator
1.Functionalities:
* Create/update charting (Popular/Most Rated etc)
* Delete reported users
* Add, Delete Eateries
* Delete ratings

2.Relationships:

with other users
* View all other user information
* Delete users,Eateries
* Delete user reviews

with domain objects
* Delete user profiles
* Delete Eatery

**Anonymous User**

1.Functionalities:
* Search for Eateries

**Domain Objects:**
Eatery
Users
Cuisines
Favourite-List
 
