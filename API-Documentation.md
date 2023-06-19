# Fractal



##  User Authentication and Authorization
### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: Endpoints that require authentication

 *  Error Response: Require authentication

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

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

* Request: Endpoints that require proper authorization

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

##  User Endpoints
###  Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

* Require Authentication: No
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/auth/signup
  * Headers:
     * Content-Type: application/json
  * Body:

    ```json
    {
    "name": "Demo User",
    "username": "demouser"
    "email": "demo_user@gmail.com",
    "password": "password",
    "dark_mode_enabled": "true",
    "profile_picture_url": "example.jpg"
    }
    ```
* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
    "name": "Demo User",
    "username": "demouser"
    "email": "demo_user@gmail.com",
    "password": "password",
    "dark_mode_enabled": "true",
    "profile_picture_url": "example.jpg"
    "created_at": "06/15/2023",
    "updated_at": "06/15/2023"
}
```

* Error Response: User already exists with the specified email

  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "message": "User already exists",
    "statusCode": 403,
    "errors": {
        "email": "User with that email already exists"
    }
    }
    ```

* Error Response: Body validation errors

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": {
        "firstName": "First Name is required",
        "lastName": "Last Name is required",
        "email": "Invalid email address"
    }
    }
    ```

###  Log In a User

Authenticate and log in a user.

* Require Authentication: No
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/login
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
    "credential": "demouser",
    "password": "password"
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
      "name": "Demo User",
      "username": "demouser"
      "email": "demo_user@gmail.com",
      "password": "password",
      "dark_mode_enabled": "true",
      "profile_picture_url": "example.jpg"
      "created_at": "06/15/2023",
      "updated_at": "06/15/2023"
    }
    ```

* Error Response: Invalid credentials

  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": [
        "password : Invalid credentials."
    ]
    }
    ```

* Error response: Body validation errors

  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
    "errors": [
        "email : Email is required.",
        "password : Password is required."
    ]
    }
    ```

## Goal Endpoints
### Create a New Goal

Creates a new goal for a user.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/goals
  * Headers:
     * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Example Goal",
      "description": "This is an example goal.",
      "due_date": "2023-06-30",
      "user_id": "123456789"
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "id": "987654321",
  "title": "Example Goal",
  "description": "This is an example goal.",
  "end_date": "2023-07-18",
  "timeframe": "1 month"
  "progress": "20%"
  "created_at": "06/19/2023",
  "updated_at": "06/19/2023"
}
```

### Get goal details

Retrieves details of a specific goal.

- **Require Authentication**: Yes
- **Require Authorization**: No

**Request**

- **Method**: GET
- **URL**: `/api/goals/{goal_id}`

**Successful Response**

- **Status Code**: 200
- **Headers**:
  - Content-Type: application/json
- **Response Body**:

```json
{
  "id": "987654321",
  "title": "Example Goal",
  "description": "This is an example goal.",
  "end_date": "2023-07-18",
  "timeframe": "1 month"
  "progress": "20%"
  "created_at": "06/19/2023",
  "updated_at": "06/19/2023"
}
```

### Update Goal Details

Updates details of a specific goal.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: PUT
  * URL: /api/goals/{goal_id}
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Updated Goal",
      "description": "This is an updated goal.",
      "end_date": "2023-07-15"
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
   "id": "987654321",
  "title": "Updated Goal",
  "description": "This is an updated goal.",
  "end_date": "2023-07-18",
  "timeframe": "1 month"
  "progress": "20%"
  "created_at": "06/19/2023",
  "updated_at": "06/19/2023"
}
```
### Delete a Goal

Deletes a specific goal.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: DELETE
  * URL: /api/goals/{goal_id}

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json



### Get All Goals for a User

Retrieves all goals associated with a specific user.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/users/{user_id}/goals

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
[
  {
     "id": "987654321",
  "title": "Example Goal",
  "description": "This is an example goal.",
  "end_date": "2023-07-18",
  "timeframe": "1 month"
  "progress": "20%"
  "created_at": "06/19/2023",
  "updated_at": "06/19/2023"
  },
  {
   "id": "987654322",
  "title": "Example Goal 2",
  "description": "This is an example goal 2.",
  "end_date": "2023-07-18",
  "timeframe": "1 month"
  "progress": "20%"
  "created_at": "06/19/2023",
  "updated_at": "06/19/2023"
  }
]
```

