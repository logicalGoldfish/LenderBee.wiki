#User Endpoints

###/api/users/signup - POST
Sign up a user, no information required to append to url

###/api/users/:user - GET
Retrieve information about a single user<br>
:user = user_id 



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
:user = username

###/api/items/city/:user/:title - GET
Search for items by user's city<br>
:user = username<br>
:title = title

###/api/items/return/:itemsId  - PUT
Return an item by updating it's borrowed and borrower_id field<br>
:itemsId = item_id


#Messages Endpoints

###/api/messages/:from/:to - POST
Create a new message<br>
:from = username (current user) <br>
:to = username (recipient)

###/api/messages/:user - GET
Retrieve all of a user's messages<br>
:user = username

#Not
	app.post('/api/notifications/:item/:borrower', notifications.create);
	// app.get('/api/notifications/:user', notifications.getByUser);
	app.delete('/api/notifications/accept/:item/:borrower', notifications.acceptRequest); //--> delete all notifications for an item
	app.delete('/api/notifications/reject/:borrower/:item', notifications.rejectRequest);	