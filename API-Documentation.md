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

## SERVERS
### Get all Regular Servers associated by the Current User
Returns all the regular servers associated with the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/servers/regular/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Regular": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "App Academy",
          "imageUrl": "www.image.com",
          "isDm":False,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        },
      ]
    }
    ```
* Error response: Couldn't find a Server with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Server couldn't be found",
      "statusCode": 404
    }
    ```

### Get all DM Servers owned by the Current User
Returns all the DM servers associated with the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/servers/dm/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "DMServers": [
        {
          "id": 1,
          "ownerId": None, (userdata from redux store)
          "name": "initiator-recipient",
          "imageUrl": None,
          "isDm":True,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        
         "Users": [
            {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith",
            "email": "john.smith@gmail.com",
            "username": "JohnSmith",
            "profilePicUrl": "www.google.com"
           }
         ]
       }
      ]
    }
    ```

### Get details of a single Regular Server from an id
Return the details of a regular server specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/servers/<int:serverId>
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Regular": 
        {
          "id": 1,
          "ownerId": 1
          "name": "App Academy",
          "imageUrl": "www.google.com",
          "isDm":False,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        
         "Users": [
            {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith",
            "email": "john.smith@gmail.com",
            "username": "JohnSmith",
            "profilePicUrl": "www.google.com"
           }
         ],
         "Channels": [
            {
            "id": 1
            "name": "welcome",
            "topic": "welcome message",
            "isVoice": False,
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
           }
         ]
        }
      }
    ```



### Create a Regular Server
Creates and returns a new regular server.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/servers/regular
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    
        {
          "ownerId": 1,
          "name": "App Academy",
          "imageUrl": "www.image.com",
          "isDm":False,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        },

    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
    
        {
          "id": 1,
          "ownerId": 1,
          "name": "App Academy",
          "imageUrl": "www.image.com",
          "isDm":False,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        },
    ```


### Edits a Regular Server
Edits and returns an updated regular server.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/servers/regular/<int:serverId>
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    
        {
          "ownerId": 1,
          "name": "App Academy",
          "imageUrl": "www.image.com",
          "isDm":False,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        },

    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
    
        {
          "id": 1,
          "ownerId": 1,
          "name": "App Academy",
          "imageUrl": "www.image.com",
          "isDm":False,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        },
    ```

### Delete a Regular Server

Deletes an existing regular server.

* Require Authentication: true
* Require proper authorization: Spot must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/servers/regular/<int:serverId>
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Regular Server with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Server couldn't be found",
      "statusCode": 404
    }
    ```

## CHANNELS

### Get details of a single channel from an id
Return the details of a channel specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/channels/<int:channelId>
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Channels": [
            {
            "id": 1
            "name": "welcome",
            "topic": "welcome message",
            "isVoice": False,
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
          
          "Messages": [
               {
                "id": 1,
                "serverId": 1,
                "channelId": 1,
                "userId": 1.
                "body": "hi, there!"
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
               }
            ]
           }
         ]
        }
      }
    ```
### Creates a Channel
Creates and returns a new channel.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/channels
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
            {
            "name": "welcome",
            "topic": "welcome message",
            "isVoice": False,
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
            {
            "id": 1
            "name": "welcome",
            "topic": "welcome message",
            "isVoice": False,
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            }
    ```

### Edits a Channel
Edits and returns an updated channel.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/channels/<int:channelId>
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    
            {
            "id": 1
            "name": "welcome",
            "topic": "welcome message",
            "isVoice": False,
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            }

    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

  ```json
    
            {
            "id": 1
            "name": "welcome",
            "topic": "welcome message",
            "isVoice": False,
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            }
    ```

### Delete a Channel

Deletes an existing channel.

* Require Authentication: true
* Require proper authorization: Channel must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/channels/<int:channelId>
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a channel with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Channel couldn't be found",
      "statusCode": 404
    }
    ```


