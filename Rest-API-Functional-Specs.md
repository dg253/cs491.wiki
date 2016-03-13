#Rest API Functionality Specs
###This document describes the functional specifications for our Python Rest API.

####Our method of authentication is JSON Web Tokens (JWT). This is a token that must be passed in to the request headers in order to access any protected API route. All routes will be labeled either _public_ or _protected_

##/api/auth - Authenticate: POST (_public_)
###Upon validation, returns a JWT that allows access our API's protected routes.

* POST- **Get a JWT**
	* Request: `body: { email: "yazeed@test.com", password: "yazeed" }`
	* Response: `{ success: true, token: token }`

##/api/users - all users: POST (_public_), GET (_protected_)
###Create new users, and retrieve all existing ones.

* POST- **Create a new user**
	* Request: 
		* `body: { email: "yazeed@test.com", password: "yazeed", firstName: "Yazeed", lastName: "Bzadough" }`
	* Response: `{ success: true, message: "User has been created", dateJoined: "3/13/2016" }`
* GET- **Retrieve all users in an array**
	* Request:
		* `headers: { token: "validJWT" }`
	* Response: `{ success: true, users: [allUsers] }`

##/api/users/:email - single user: GET, PUT, DELETE (_all protected_)	
###Find a user by email, and retrieve, edit, or delete them.

* GET- **Retrieve a user by email**
	* Request:
		* `headers: { token: "validJWT" }`
		* `urlParams: { email: yazeed@test.com }`
	* Response: `{ success: true, user: user }`
* PUT- **Edit a user's information**
	* Request:
		* `body: { token: "validJWT", password: "newPassword" }`
		* `urlParams: { email: "yazeed@test.com" }`
	* Response: `{ success: true, message: "User successfully updated", datePassModified: "1457907282196" }`
* Delete- **Delete a user**
	* Request:
		* `headers: { token: "validJWT" }`
		* `urlParams: { email: "yazeed@test.com" }`
	* Response: `{ success: true, message: "User successfully updated" }`


##/api/transactions - all transactions: GET (_protected_)
###Create new transactions, and retrieve all existing ones.

* GET- **Retrieve all transactions in an array**
	* Request:
		* `headers: { token: "validJWT" }`
	* Response: `{ success: true, transactions: [allTransactions] }`

##/api/:email/transactions - user's transactions: GET, POST (_all protected_)
###Create a new transaction for a user, or retrieve all of their existing ones.

* GET- **Retrieve all of a user's transactions in an array**
	* Request:
		* `headers: { token: "validJWT" }`
		* `urlParams: { email: "yazeed@test.com" }`
	* Response: `{ success: true, transactions: [allTransactions] }`
* POST- **Create a new transaction under this user's account**
	* Request:
		* `urlParams: { email: "yazeed@test.com" }`
		* `body: { token: "validJWT", transaction: { name: "full-time job", type: "credit", amount: "1000", date: "1457907282196", merchantName: "Beacon One", description: "Bi-weekly salary from work", frequency: "biweekly" }}`
	* Response: `{ success: true, message: "Transaction has been created" }`

##/api/:email/transactions/:uuid - single transaction: GET, PUT, DELETE (_all protected_)
###Find a single transaction belonging to a user using its unique identifier

* GET- **Retrieve a single transaction**
	* Request:
		* `headers: { token: "validJWT" }`,
		* `urlParams: { email: "yazeed@test.com", uuid: "uniqueID" }`
	* Response: `{ success: true, transaction: { transaction } }`
* PUT- **Edit a transaction**
	* Request:
		* `body: { token: "validJWT", transaction: { name: "part-time job", merchantName: "McDonald's", amount: "450", frequency: "weekly" } }`
		* `urlParams: { email: "yazeed@test.com" }`
	* Response: `{ success: true, message: "User successfully updated", datePassModified: "1457907282196" }`
* Delete- **Delete a transaction**
	* Request:
		* `headers: { token: "validJWT" }`
		* `urlParams: { email: "yazeed@test.com" }`
	* Response: `{ success: true, message: "User successfully updated" }`