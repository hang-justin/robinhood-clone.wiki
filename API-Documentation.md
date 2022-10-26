## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
      "portfolio" :
    }
```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
```

## Cryptocurrency
### Get all cryptocurrencies prices based on user's account creation date
Returns all cryptocurrencies and prices that the current user owns

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/crypto/all
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "crypto": [
        {
          "id": "bitcoin",
          "prices": {
               "date": {
                   "date": "2021-11-19 20:39:36",
                   "price": 3.50
               }
          }
        },
      ]
    }
```

### Get specific crypto data based on id
Returns a specific cryptocurrency and returns its **historical** prices

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/crypto/{crypto_id}
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	{
		"id": "bitcoin",
        "prices" : [
	        "date": "2021-11-19 20:39:36",
			"price": 3.50
			]
		"last_updated": "2021-11-19 20:39:36",
    }
```

## Portfolio
### Get current user's portfolio
Return all of the assets owned in the current_user's portfolio.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/portfolio
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	[
		{
			"coin_id":  "bitcoin",
			"qty" 5,
		},
	]
```



### Post an asset in current user's portfolio
Buy an asset that the current user doesn't have yet

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/portfolio/buy/{crypto_id}
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "crypto_id": "bitcoin",
          "qty": 1,
          "createdAt": "2021-11-19 20:39:36",
	 }
```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "crypto_id": "bitcoin",
          "qty": 1,
          "createdAt": "2021-11-19 20:39:36",
	 }
```


### Update an asset in current user's portfolio
Edits and returns an asset in the user's portfolio.
Buying : This route is used when the current_user buys more of an asset that current_user already owns.
Selling: This route is used when the current_user sells less than the total qty of the asset that the current_user has.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/portfolio/{transaction_type}/{crypto_id}
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "crypto_id": "bitcoin",
          "qty": 1,
          "createdAt": "2021-11-19 20:39:36",
	 }
```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "crypto_id": "bitcoin",
          "qty": 1,
          "createdAt": "2021-11-19 20:39:36",
	 }
```

### Delete an asset in the current_user's portfolio
Deletes an asset in the current user's portfolio.
This route is used when the current_user decides to sell all of an asset

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/portfolio
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "crypto_id": "bitcoin",
          "createdAt": "2021-11-19 20:39:36",
	 }
```

* Error response: Asset not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "No asset could be found",
      "statusCode": 404
    }
 ```

## Watchlist
### Get all watchlist by current user 
Return all watchlists created by the user

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/watchlist
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	[
		{
			"id": 1
			"name": "My coins",
			"coins": [
				"coin_id": "bitcoin",
				],
		},
	]
```

### Post a watchlist
Create a new watchlist

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/watchlist
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "name": "My new list",
	 }
```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "id": 1,
	      "name": "My new list",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
	 }
```


### Edit item in watchlist
Edit an item in the watchlist

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/watchlist/{watchlist_id}/{coin_id}
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "watchlist_id": 1,
	      "add": true,
	      "remove": false
          "coin_id": "bitcoin"
          "createdAt": "2021-11-19 20:39:36",
	 }
```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "watchlist_id": 1,
          "watchlist_name": "My new list",
          "coins": [
		          {
			          "coin_id": "bitcoin"
			      },
		      ],
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36",
	 }
```

### Delete a watchlist
Deletes a watchlist

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/watchlist/{watchlist_id}
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	 {
	      "watchlist_id": 1,
          "watchlist_name": "My new list",
          "createdAt": "2021-11-19 20:39:36",
	 }
```

* Error response: Watchlist not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "No watchlist could be found",
      "statusCode": 404
    }
 ```


## Transactions
### Get all transactions by current user 
Return all transactions created by the user

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/transactions
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	[
		{
			"id": 1
			"coin_id": "bitcoin",
			"price": 3.50
			"createdAt": "2021-11-19 20:39:36",
		},
	]
```