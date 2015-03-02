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
###/api/reviews/users/:lender_id/:borrower_id/:item_id - POST
Create two blank reviews:
* lender rating the borrower
* borrower rating the lender/item

:lender_id = primary key of user lending the item<br/>
:borrower_id = primary key of user borrowing the item<br/>
:item_id = primary key of item that was borrowed<br/>

####Controller - reviews.createPending
Response is an array of the two blank reviews that were created.

Example response:
```Javascript
[
    {
        "id": null,
        "rating": null,
        "review": null,
        "createdAt": "2015-03-02T00:52:00.000Z",
        "updatedAt": "2015-03-02T00:52:00.000Z",
        "reviewee_id": "4",
        "reviewer_id": "1",
        "item_id": "1"
    },
    {
        "id": null,
        "rating": null,
        "review": null,
        "createdAt": "2015-03-02T00:52:00.000Z",
        "updatedAt": "2015-03-02T00:52:00.000Z",
        "reviewee_id": "1",
        "reviewer_id": "4",
        "item_id": "1"
    }
]
```

###/api/reviews/user/:userId - GET
Fetch user reviews<br>
:userId = primary key of user<br/>
####Controller - reviews.getReviews
Response is an array of all the reviews for the user. Nested is information about the reviewer and the item.

Example response:
```Javascript
[
    {
        "id": 2,
        "rating": 5,
        "review": "This was totally awesome!",
        "createdAt": "2015-03-02T00:52:00.000Z",
        "updatedAt": "2015-03-02T00:52:00.000Z",
        "reviewee_id": 1,
        "reviewer_id": 4,
        "item_id": 1,
        "reviewer": {
            "id": 4,
            "fbid": null,
            "username": "samin",
            "firstname": "Samin",
            "lastname": "Sepasi",
            "fbprofile": null,
            "rating": 0,
            "beebucks": 20,
            "city": null,
            "state": null,
            "street": null,
            "country": null,
            "zipcode": null,
            "fbpicture": null,
            "createdAt": "2015-02-28T22:35:34.000Z",
            "updatedAt": "2015-02-28T22:35:34.000Z"
        },
        "item": {
            "id": 1,
            "title": "headphones",
            "description": "These are my brand new headphones. They sounds real good.",
            "beebucks": 2000,
            "borrowed": true,
            "city": null,
            "street": null,
            "state": null,
            "country": null,
            "imageurl": null,
            "createdAt": "2015-02-28T22:35:44.000Z",
            "updatedAt": "2015-03-01T22:01:11.000Z",
            "borrower_id": 4,
            "lender_id": 1
        }
    }
]
```

###/api/reviews/:reviewId/update - PUT
Updates the review rating and review, updates reviewee with average rating<br/>
:reviewId = primary key for review to be updated<br/>
`req.body.rating` = rating<br/>
`req.body.review` = review<br/>

####Controller - reviews.updateOne
Response is an array where the first element is the number of affected rows.

Example response:
```Javascript
[1]
```

###/api/reviews/:userId - GET
Fetches all pending reviews of the user<br/>
:userId = primary key of the user<br/>

####Controller - reviews.getPendingReviews
Response is an array of all pending reviews where the user is the reviewer.
Nested in the person to be reviewed under `reviewee` and the item associated with the review under `item`.

Example response:
```Javascript
[
    {
        "id": 2,
        "rating": null,
        "review": null,
        "createdAt": "2015-03-02T00:52:00.000Z",
        "updatedAt": "2015-03-02T00:52:00.000Z",
        "reviewee_id": 1,
        "reviewer_id": 4,
        "item_id": 1,
        "reviewee": {
            "id": 1,
            "fbid": null,
            "username": "devin",
            "firstname": "Devin",
            "lastname": "Otway",
            "fbprofile": null,
            "rating": 0,
            "beebucks": 20,
            "city": null,
            "state": null,
            "street": null,
            "country": null,
            "zipcode": null,
            "fbpicture": null,
            "createdAt": "2015-02-28T22:35:28.000Z",
            "updatedAt": "2015-02-28T22:35:28.000Z"
        },
        "item": {
            "id": 1,
            "title": "headphones",
            "description": "These are my brand new headphones. They sounds real good.",
            "beebucks": 2000,
            "borrowed": true,
            "city": null,
            "street": null,
            "state": null,
            "country": null,
            "imageurl": null,
            "createdAt": "2015-02-28T22:35:44.000Z",
            "updatedAt": "2015-03-01T22:01:11.000Z",
            "borrower_id": 4,
            "lender_id": 1
        }
    }
]
```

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
:userId = primary key id of user

####Controller - messages.getMessages
Response is an array of all messages sent by or sent to the user. Nested under each message are the keys `to` and `from` that contains the users' information.

Example response:
```Javascript
[
    {
        "id": 1,
        "message": "hello what are u doin",
        "createdAt": "2015-03-01T22:22:22.000Z",
        "updatedAt": "2015-03-01T22:22:22.000Z",
        "to_id": 2,
        "from_id": 3,
        "to": {
            "id": 2,
            "fbid": null,
            "username": "matt",
            "firstname": "Matt",
            "lastname": "Polland",
            "fbprofile": null,
            "rating": 0,
            "beebucks": 20,
            "city": null,
            "state": null,
            "street": null,
            "country": null,
            "zipcode": null,
            "fbpicture": null,
            "createdAt": "2015-02-28T22:35:30.000Z",
            "updatedAt": "2015-02-28T22:35:30.000Z"
        },
        "from": {
            "id": 3,
            "fbid": null,
            "username": "christine",
            "firstname": "Christine",
            "lastname": "Lee",
            "fbprofile": null,
            "rating": 0,
            "beebucks": 20,
            "city": null,
            "state": null,
            "street": null,
            "country": null,
            "zipcode": null,
            "fbpicture": null,
            "createdAt": "2015-02-28T22:35:31.000Z",
            "updatedAt": "2015-02-28T22:35:31.000Z"
        }
    }
]
```

#Notifications Endpoints
###/api/notifications/:itemId/:borrowerId - POST <br>
Create a notification when a borrower requests an item <br>
:itemId = primary key id of item<br>
:borrowerId = primary key of borrower<br>
####Controller - notifications.create
Response is the newly created notification. Duplicate notifications cannot be created.
Referenced item IDs and user IDs must be present in their respective tables.
Example response:
```Javascript
{
    "id": 6,
    "itemreq_id": "1",
    "userreq_id": "5",
    "updatedAt": "2015-02-28T22:15:54.000Z",
    "createdAt": "2015-02-28T22:15:54.000Z"
}
```

###/api/notifications/:userId - GET <br />
Gets all items and the users that have requested the items owned by the user logged in <br />
:userId = primary key id of user logged in <br/>
####Controller - notifications.getByUser
Response is an array of all items owned by the user. Nested under each item is a parameter `Users` that is an array containing all users requesting that item.
Example response:
```Javascript
[
    {
        "id": 1,
        "title": "headphones",
        "description": "These are my brand new headphones. They sounds real good.",
        "beebucks": 2000,
        "borrowed": false,
        "city": null,
        "street": null,
        "state": null,
        "country": null,
        "imageurl": null,
        "createdAt": "2015-02-28T22:35:44.000Z",
        "updatedAt": "2015-02-28T22:35:44.000Z",
        "borrower_id": null,
        "lender_id": 1,
        "Users": [
            {
                "id": 5,
                "fbid": null,
                "username": "vijay",
                "firstname": "Vijay",
                "lastname": "Ram",
                "fbprofile": null,
                "rating": 0,
                "beebucks": 20,
                "city": null,
                "state": null,
                "street": null,
                "country": null,
                "zipcode": null,
                "fbpicture": null,
                "createdAt": "2015-02-28T22:35:38.000Z",
                "updatedAt": "2015-02-28T22:35:38.000Z",
                "Notification": {
                    "id": 1,
                    "createdAt": "2015-02-28T22:56:41.000Z",
                    "updatedAt": "2015-02-28T22:56:41.000Z",
                    "UserId": 5,
                    "ItemId": 1
                }
            },
            {
                "id": 2,
                "fbid": null,
                "username": "matt",
                "firstname": "Matt",
                "lastname": "Polland",
                "fbprofile": null,
                "rating": 0,
                "beebucks": 20,
                "city": null,
                "state": null,
                "street": null,
                "country": null,
                "zipcode": null,
                "fbpicture": null,
                "createdAt": "2015-02-28T22:35:30.000Z",
                "updatedAt": "2015-02-28T22:35:30.000Z",
                "Notification": {
                    "id": 4,
                    "createdAt": "2015-02-28T23:38:47.000Z",
                    "updatedAt": "2015-02-28T23:38:47.000Z",
                    "UserId": 2,
                    "ItemId": 1
                }
            }
        ]
    }
]
```


###/api/notifications/accept/:itemId/:borrowerId - DELETE <br>
Delete all instances of an item request when a lender accepts a request and changes `borrower_id` attribute of item to the accepted requestor.<br/>
The price of the item is deducted from the borrower and added to the lender.
:itemId = item_id<br>
:borrowerId = borrower_id<br/>
####Controller - notifications.acceptRequest
Response is a success message.<br/>
```javascript
This item has been updated and borrowed
```


###/api/notifications/reject/:itemId/:borrowerId - DELETE <br>
Delete all instances of a user's request when a lender rejects a request <br>
:borrowerId = borrower_id <br>
:itemId = item_id
####Controller - notifications.rejectRequest
Response is a success message.<br/>
```javascript
the users request for the item has been removed
```