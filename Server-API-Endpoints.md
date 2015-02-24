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
###/api/items/return/:itemsId  - PUT


	//API routes for messages (can amend as we decide what we need)


	app.post('/api/messages/:from/:to', messages.create); //WORKS
	app.get('/api/messages/:user', messages.getMessages); //WORKS


	//API routes for notifications (can amend as we decide what we need)
  //very serious mismatch between what i'm writing and what may be expected on front-end
	app.post('/api/notifications/:item/:borrower', notifications.create);
	// app.get('/api/notifications/:user', notifications.getByUser);
	app.delete('/api/notifications/accept/:item/:borrower', notifications.acceptRequest); //--> delete all notifications for an item
	app.delete('/api/notifications/reject/:borrower/:item', notifications.rejectRequest);	