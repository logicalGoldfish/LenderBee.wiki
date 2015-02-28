#User Endpoints

###/api/users/signup - POST
Sign up a user, no information required to append to url

###/api/users/test - GET
checks whether a user is in the database, requires user id in req

###/api/users/:userID - GET
Retrieve information about a single user<br>
:user = user_id 

###/api/users/loc - POST
attaches location information to session



#Reviews Endpoints
###/api/reviews/:user - POST
Create a review for a user<br>
:user = user_id

###/api/reviews/user/:user - GET
Fetch user reviews<br>
:user = user_id


#Items Endpoints

###/api/items/:user - POST
Create a new item for a user<br>
:user = id --> This is the id auto-assigned by the database

###/api/items/city/:user/:title - GET
Search for items by user's city<br>
:user = id --> This is the id auto-assigned by the database<br>
:title = title

###/api/items/return/:itemsId  - PUT
Return an item by updating it's borrowed and borrower_id field<br>
:itemsId = item_id --> This is the id auto-assigned by the database


#Messages Endpoints

###/api/messages/:fromId/:toId - POST
Create a new message<br>
:fromId = --> current user's Id This is the id auto-assigned by the database <br>
:toId = recipient user Id  This is the id auto-assigned by the database(recipient)

###/api/messages/:userId - GET
Retrieve all of a user's messages<br>
:user = userId This is the id auto-assigned by the database

#Notifications Endpoints
###/api/notifications/:itemId/:borrowerId - POST <br>
Create a notification when a borrower requests an item <br>
:itemId = primary key id of item<br>
:borrowerId = primary key of borrower<br>
####Controller - notifications.create
Response is the newly created notification. Duplicate notifications cannot be created.
Referenced item IDs and user IDs must be present in their respective tables.
```Javascript
{
    "id": 6,
    "itemreq_id": "1",
    "userreq_id": "5",
    "updatedAt": "2015-02-28T22:15:54.000Z",
    "createdAt": "2015-02-28T22:15:54.000Z"
}
```

###/api/notifications/accept/:item/:borrower - DELETE <br>
Delete all instances of an item request when a lender accepts a request
:item = item_id<br>
:borrower = borrower_id

###/api/notifications/reject/:borrower/:item - DELETE <br>
Delete all instances of a user's request when a lender rejects a request <br>
:borrower = borrower_id <br>
:item = item_id
