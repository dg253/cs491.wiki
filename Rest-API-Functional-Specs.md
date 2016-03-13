#Rest API Functionality Specs
###This document describes the functional specifications for our our Python Rest API

##/api/users - all users

###This route handles management for _all_ users. You can get all users, and create a new user.

* Get- Returns all users
	* Request: 
	* Response: `[allUsers: allUsers]`
* Post- Create a new user
	* Request: ` {firstName, lastName, email, password }`
	* Response: `{ success, message }`

***

##/api/users/:id - single user
###This route handles the management of a _single_ user. You can get, update, or delete a single user.

* Get- Returns a single user
	* Request: `{ userId }`	
	* Response: `{ success, user: user }`
* Put- Edit a user
	* Request: `{ userId, password }`
	* Response: `{ success, message }` 
* Delete- Delete a user
	* Request: `{ userId }`
	* Response: `{ success, message }`

***

##/api/transactions - all transactions
###This route handles management for _all_ transactions. You can get all transactions, and create a new transaction.

* Get- Returns all transaction
	* Request: 
	* Response: `[allTransactions: allTransactions]`
* Post- Create a new transaction
	* Request: ` { transactionInfo }`
	* Response: `{ success, message }`

***

##/api/transactions/userId
###This route handles the transactions of a _single_ user. You can get all transactions, or create a new one under this user's name

* Get- Returns all of that user's transactions
	* Request: `{ userId }`	
	* Response: `[allTransactions: allTransactions]`
* Post- Create a new transaction for this user
	* Request: `{ userId, transactionInfo }`
	* Response: `{ success, message }`

***