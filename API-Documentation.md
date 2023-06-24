 Fractal API Endpoints
 ================

##  User Authentication and Authorization
### All endpoints that require authentication

> All endpoints that require a current user to be logged in.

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

***

### All endpoints that require proper authorization

> All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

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

***

##  User Endpoints
###  Sign Up a User

> Creates a new user, logs them in as the current user, and returns the current user's information.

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
        "email": "User with that email/username already exists"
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
        "name": "Name is required",
        "username": "Username is required",
        "password": "Password is required",
        "email": "Invalid email address"
  } 
 }
```

###  Log In a User

> Authenticate and log in a user.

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
        "credential : Username or Email is required.",
        "password : Password is required."
    ]
  }
```

***

## Goal Endpoints
### Create a New Goal

> Creates a new goal for a user.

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
     "title": "Example Goal",
     "description": "This is an example goal.",
     "end_date": "2023-07-18",
     "timeframe": "1 month"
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
    "timeframe": "1 month",
    "progress": "0%",
    "created_at": "06/19/2023",
    "updated_at": "06/19/2023"
 }
```

### Get goal details

> Retrieves details of a specific goal.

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
  "timeframe": "1 month",
  "progress": "20%",
  "created_at": "06/19/2023",
  "updated_at": "06/19/2023"
}
```

### Update Goal Details

> Updates details of a specific goal.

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
      "title": "Updated Goal",
      "description": "This is an updated goal.",
      "end_date": "2023-07-15",
      "timeframe": "20 days"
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

> Deletes a specific goal.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: DELETE
  * URL: /api/goals/{goal_id}

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json



### Get All Goals for current User

> Retrieves all goals associated with the current user.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/goals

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

***

## To-Do Endpoints
### Create a New To-Do

> Creates a new to-do item.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/todos
  * Headers:
     * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Example To-Do",
      "priority": 2,
      "time_slot": "10:00 AM - 11:00 AM",
      "description": "This is an example to-do item.",
      "notes": "Remember to complete the task on time.",
      "reminder": true,
      "completed": false,
      "goal_id": 123,
      "daily_planner_slot_id": 456
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
      "id": 789,
      "name": "Example To-Do",
      "priority": 2,
      "time_slot": "10:00 AM - 11:00 AM",
      "description": "This is an example to-do item.",
      "notes": "Remember to complete the task on time.",
      "reminder": true,
      "completed": false,
      "goal_id": 123,
      "daily_planner_slot_id": 456,
      "created_at": "2023-06-19 10:30:00",
      "updated_at": "2023-06-19 10:30:00"
    }
    ```

### Get To-Do Details

> Retrieves details of a specific to-do item.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/todos/{todo_id}

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "id": 789,
  "name": "Example To-Do",
  "priority": 2,
  "time_slot": "10:00 AM - 11:00 AM",
  "description": "This is an example to-do item.",
  "notes": "Remember to complete the task on time.",
  "reminder": true,
  "completed": false,
  "goal_id": 123,
  "daily_planner_slot_id": 456,
  "created_at": "2023-06-19 10:30:00",
  "updated_at": "2023-06-19 10:30:00"
}
```

### Update To-Do Details

> Updates the details of a specific to-do item.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: PUT
  * URL: /api/todos/{todo_id}
  * Headers:
     * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Updated To-Do",
      "priority": 3,
      "time_slot": "9:00 AM - 10:00 AM",
      "description": "This is an updated to-do item.",
      "notes": "Remember to complete the task on time.",
      "reminder": true,
      "completed": false,
      "goal_id": 123,
      "daily_planner_slot_id": 456
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

    ```json
    {
      "id": 789,
      "name": "Updated To-Do",
      "priority": 3,
      "time_slot": "9:00 AM - 10:00 AM",
      "description": "This is an updated to-do item.",
      "notes": "Remember to complete the task on time.",
      "reminder": true,
      "completed": false,
      "goal_id": 123,
      "daily_planner_slot_id": 456,
      "created_at": "2023-06-19 10:30:00",
      "updated_at": "2023-06-19 11:30:00"
    }
    ```

***

### Delete a To-Do

> Deletes a specific to-do item.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: DELETE
  * URL: /api/todos/{todo_id}

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "message": "To-Do with ID 789 has been deleted successfully."
}
```
### Get All To-Dos for a Specific Goal

> Retrieves all to-do items associated with a specific goal.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/goals/{goal_id}/todos

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "goal_id": 123,
  "todos": [
    {
      "id": 789,
      "name": "Example To-Do 1",
      "priority": 2,
      "time_slot": "10:00 AM - 11:00 AM",
      "description": "This is an example to-do item 1.",
      "notes": "Remember to complete the task on time.",
      "reminder": true,
      "completed": false,
      "created_at": "2023-06-19 10:30:00",
      "updated_at": "2023-06-19 10:30:00"
    },
    {
      "id": 987,
      "name": "Example To-Do 2",
      "priority": 1,
      "time_slot": "2:00 PM - 3:00 PM",
      "description": "This is an example to-do item 2.",
      "notes": "Complete the task before the deadline.",
      "reminder": false,
      "completed": true,
      "created_at": "2023-06-19 11:30:00",
      "updated_at": "2023-06-19 11:30:00"
    }
  ]
}
```

### Get All To-Dos for current User

> Retrieves all to-do items associated with the current user.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/todos

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "todos": [
    {
      "id": 789,
      "name": "Example To-Do 1",
      "priority": 2,
      "time_slot": "10:00 AM - 11:00 AM",
      "description": "This is an example to-do item 1.",
      "notes": "Remember to complete the task on time.",
      "reminder": true,
      "completed": false,
      "created_at": "2023-06-19 10:30:00",
      "updated_at": "2023-06-19 10:30:00"
    },
    {
      "id": 987,
      "name": "Example To-Do 2",
      "priority": 1,
      "time_slot": "2:00 PM - 3:00 PM",
      "description": "This is an example to-do item 2.",
      "notes": "Complete the task before the deadline.",
      "reminder": false,
      "completed": true,
      "created_at": "2023-06-19 11:30:00",
      "updated_at": "2023-06-19 11:30:00"
    }
  ]
}
```


***

# Reminder Endpoints 
### Create a New Reminder

> Creates a new reminder for a specific to-do item.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/reminders
  * Headers:
     * Content-Type: application/json
  * Body:

    ```json
    {
      "todo_id": 789
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "id": 123,
  "todo_id": 789,
  "created_at": "2023-06-19 12:00:00",
  "updated_at": "2023-06-19 12:00:00"
}
```

### Get Reminder Details

> Retrieves the details of a specific reminder.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/reminders/{reminder_id}

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "id": 123,
  "todo_id": 789,
  "created_at": "2023-06-19 12:00:00",
  "updated_at": "2023-06-19 12:00:00"
}
```

### Update Reminder Details

> Updates the details of a specific reminder.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: PUT
  * URL: /api/reminders/{reminder_id}
  * Headers:
     * Content-Type: application/json
  * Body:

    ```json
    {
      "todo_id": 789
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "id": 123,
  "todo_id": 789,
  "created_at": "2023-06-19 12:00:00",
  "updated_at": "2023-06-19 13:00:00"
}
```
### Delete a Reminder

> Deletes a specific reminder.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: DELETE
  * URL: /api/reminders/{reminder_id}

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "message": "Reminder with ID 123 has been deleted successfully."
}
```

### Get All Reminders for current User

> Retrieves all reminders associated with the current user.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/todos/reminders

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "reminders": [
    {
      "id": 789,
      "todo_id": 456,
      "created_at": "2023-06-19 12:00:00",
      "updated_at": "2023-06-19 12:00:00"
    },
    {
      "id": 987,
      "todo_id": 654,
      "created_at": "2023-06-19 13:00:00",
      "updated_at": "2023-06-19 13:00:00"
    }
  ]
}
```

***

# Daily Planner Endpoints
### Get Daily Planner for a Specific Date

> Retrieves the daily planner for a specific date.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/daily-planner/{date}

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "date": "2023-06-19",
  "slots": [
    {
      "id": 123,
      "start_time": "09:00",
      "end_time": "10:00",
      "created_at": "2023-06-19 08:00:00",
      "updated_at": "2023-06-19 08:00:00"
    },
    {
      "id": 456,
      "start_time": "10:00",
      "end_time": "11:00",
      "created_at": "2023-06-19 09:00:00",
      "updated_at": "2023-06-19 09:00:00"
    }
  ]
}
```

### Get Time Slots for a Specific Daily Planner

> Retrieves the time slots for a specific daily planner.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: GET
  * URL: /api/daily-planner/{date}/slots

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "date": "2023-06-19",
  "slots": [
    {
      "id": 123,
      "start_time": "09:00",
      "end_time": "10:00",
      "created_at": "2023-06-19 08:00:00",
      "updated_at": "2023-06-19 08:00:00"
    },
    {
      "id": 456,
      "start_time": "10:00",
      "end_time": "11:00",
      "created_at": "2023-06-19 09:00:00",
      "updated_at": "2023-06-19 09:00:00"
    }
  ]
}
```

### Add a To-Do to the Daily Planner for a Specific Date

> Adds a to-do to the daily planner for a specific date.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: POST
  * URL: /api/daily-planner/{date}/todos
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Example To-Do",
      "priority": 1,
      "time_slot": "10:00-11:00",
      "description": "This is an example to-do.",
      "notes": "Additional notes for the to-do"
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "id": 123,
  "name": "Example To-Do",
  "priority": 1,
  "time_slot": "10:00-11:00",
  "description": "This is an example to-do.",
  "notes": "Additional notes for the to-do",
  "created_at": "2023-06-19 09:00:00",
  "updated_at": "2023-06-19 09:00:00"
}
```

### Update a To-Do in the Daily Planner

> Updates a to-do in the daily planner.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: PUT
  * URL: /api/daily-planner/todos/{todo_id}
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Updated To-Do",
      "priority": 2,
      "time_slot": "09:00-10:00",
      "description": "This is an updated to-do.",
      "notes": "Additional notes for the updated to-do"
    }
    ```

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "id": 123,
  "name": "Updated To-Do",
  "priority": 2,
  "time_slot": "09:00-10:00",
  "description": "This is an updated to-do.",
  "notes": "Additional notes for the updated to-do",
  "created_at": "2023-06-19 09:00:00",
  "updated_at": "2023-06-19 10:00:00"
}
```

### Remove a To-Do from the Daily Planner

> Removes a to-do from the daily planner.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: DELETE
  * URL: /api/daily-planner/todos/{todo_id}

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "message": "To-Do successfully removed from the daily planner."
}
```

### Mark a To-Do as Completed in the Daily Planner

Marks a to-do as completed in the daily planner.

* Require Authentication: Yes
* Require Authorization: No

* Request

  * Method: PUT
  * URL: /api/daily-planner/todos/{todo_id}/completed

* Successful Response

  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Response Body:

```json
{
  "message": "To-Do successfully marked as completed in the daily planner."
}
```



