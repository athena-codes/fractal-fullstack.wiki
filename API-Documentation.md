Log In a User
Authenticate and log in a user.

Require Authentication: No

Require Authorization: No

Request

Method: POST
URL: /api/login
Headers:
Content-Type: application/json
Body:
json
Copy code
{
  "email": "john.smith@gmail.com",
  "password": "secret password"
}
Successful Response

Status Code: 200
Headers:
Content-Type: application/json
Response Body:
json
Copy code
{
  "assigned_tasks": [
    1
  ],
  "comments": [
    2
  ],
  "created_at": "05/31/2023",
  "email": "marnie@aa.io",
  "firstName": "Marnie",
  "id": 2,
  "lastName": "Johnson",
  "owned_projects": [
    2
  ],
  "owned_tasks": [
    2
  ],
  "owned_teams": [
    2
  ],
  "user_teams": []
}
Error Response: Invalid credentials

Status Code: 401

Headers:

Content-Type: application/json
Response Body:

json
Copy code
{
  "errors": [
    "password : Invalid credentials."
  ]
}
Error response: Body validation errors

Status Code: 400

Headers:

Content-Type: application/json
Response Body:

json
Copy code
{
  "errors": [
    "email : Email is required.",
    "password : Password is required."
  ]
}
Create a New User
Create a new user.

Require Authentication: No

Require Authorization: No

Request

Method: POST
URL: /api/users
Headers:
Content-Type: application/json
Body:
json
Copy code
{
  "email": "john.doe@example.com",
  "password": "secretpassword",
  "firstName": "John",
  "lastName": "Doe"
}
Successful Response

Status Code: 201
Headers:
Content-Type: application/json
Response Body:
json
Copy code
{
  "id": 1,
  "email": "john.doe@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "created_at": "2023-06-16T12:00:00Z",
  "updated_at": "2023-06-16T12:00:00Z"
}
Error Response: Invalid input

Status Code: 400

Headers:

Content-Type: application/json
Response Body:

json
Copy code
{
  "errors": [
    "email : Email is required.",
    "password : Password is required."
  ]
}
Get User Details
Retrieve details of a user.

Require Authentication: Yes

Require Authorization: Yes

Request

Method: GET
URL: /api/users/{user_id}
Headers:
Authorization: Bearer {access_token}
Successful Response

Status Code: 200
Headers:
Content-Type: application/json
Response Body:
json
Copy code
{
  "id": 1,
  "email": "john.doe@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "created_at": "2023-06-16T12:00:00Z",
  "updated_at": "2023-06-16T12:00:00Z"
}
Error Response: User not found

Status Code: 404

Headers:

Content-Type: application/json
Response Body:

json
Copy code
{
  "errors": [
    "User not found."
  ]
}
Update User Details
Update details of a user.

Require Authentication: Yes

Require Authorization: Yes

Request

Method: PUT
URL: /api/users/{user_id}
Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
Body:
json
Copy code
{
  "email": "newemail@example.com",
  "firstName": "New First Name",
  "lastName": "New Last Name"
}
Successful Response

Status Code: 200
Headers:
Content-Type: application/json
Response Body:
json
Copy code
{
  "id": 1,
  "email": "newemail@example.com",
  "firstName": "New First Name",
  "lastName": "New Last Name",
  "created_at": "2023-06-16T12:00:00Z",
  "updated_at": "2023-06-17T10:30:00Z"
}
Error Response: User not found

Status Code: 404

Headers:

Content-Type: application/json
Response Body:

json
Copy code
{
  "errors": [
    "User not found."
  ]
}
Delete a User
Delete a user.

Require Authentication: Yes

Require Authorization: Yes

Request

Method: DELETE
URL: /api/users/{user_id}
Headers:
Authorization: Bearer {access_token}
Successful Response

Status Code: 204
Headers:
Content-Type: application/json
Error Response: User not found

Status Code: 404

Headers:

Content-Type: application/json
Response Body:

json
Copy code
{
  "errors": [
    "User not found."
  ]
}