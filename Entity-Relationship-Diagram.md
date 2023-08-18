## `users`

| Column Name        | Data Type | Details                       |
|--------------------|-----------|-------------------------------|
| id                 | integer   | not null, primary key         |
| username           | varchar   | not null                      |
| email              | varchar   | not null                      |
| password           | varchar   | not null                      |
| profile_picture_url| varchar   | default                       |
| dark_mode_enabled  | boolean   |                               |
| created_at         | timestamp | not null                      |
| updated_at         | timestamp | not null                      |


***

## `goals`
| Column Name  | Data Type | Details                       |
|--------------|-----------|-------------------------------|
| id           | integer   | not null, primary key         |
| title        | varchar   | not null                      |
| end_date     | date      |                               |
| timeframe    | integer   | not null                      |
| description  | varchar   |                               |
| comments     | varchar   |                               |
| progress     | decimal   | default                       |
| created_at   | timestamp | not null                      |
| updated_at   | timestamp | not null                      |

> ## Goal Relationships
> * One-to-Many: A goal can have many todos (referenced by the goal_id in the "Todos" table).

***

## `to-do's`
| Column Name    | Data Type | Details                       |
|----------------|-----------|-------------------------------|
| id             | integer   | not null, primary key         |
| name           | varchar   | not null                      |
| priority       | integer   |                               |
| description    | varchar   |                               |
| notes          | varchar   |                               |
| reminder       | boolean   |                               |
| completed      | boolean   |                               |
| goal_id        | integer   | foreign key (Goals.id)        |
| created_at     | timestamp | not null                      |
| updated_at     | timestamp | not null                      |

> ## To-Do Relationships
> * Many-to-One: A todo belongs to a goal (referenced by the goal_id in the "Goals" table).
> * One-to-Many: A todo can have many reminders (referenced by the todo_id in the "Reminders" table).
> * One-to-Many: A todo can be associated with multiple time slots in the daily planner (referenced by the todo_id in the "DailyPlannerSlots" table).

***

## `reminders`
| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| id          | integer   | not null, primary key         |
| todo_id     | integer   | not null, fk (Todos.id)       |
| created_at  | timestamp | not null                      |
| updated_at  | timestamp | not null                      |

> ## Reminder Relationships
> * Many-to-One: A reminder belongs to a todo (referenced by the todo_id in the "Todos" table).

***


## `daily planner`
| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| id          | integer   | not null, primary key         |
| date        | date      | not null                      |
| created_at  | timestamp | not null                      |
| updated_at  | timestamp | not null                      |

> ## Daily Planner Relationships
> * One-to-Many: A daily planner can have many time slots (referenced by the daily_planner_id in the "DailyPlannerSlots" table).

***

## `daily planner slots`
| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| id                | integer   | not null, primary key         |
| start_time        | time      |                               |
| end_time          | time      |                               |
| daily_planner_id  | integer   | not null fk (DailyPlanner.id) |
| todo_id           | integer   | not null fk (Todos.id)        |
| created_at        | timestamp | not null                      |
| updated_at        | timestamp | not null                      |

> ## Daily Planner Slots Relationships
> * Many-to-One: A time slot belongs to a daily planner (referenced by the daily_planner_id in the "DailyPlanner" table).
> * Many-to-One: A time slot belongs to a todo (referenced by the todo_id in the "Todos" table).

## `notes`

| Column Name  | Data Type | Details                   |
|--------------|-----------|---------------------------|
| id           | integer   | not null, primary key     |
| user_id      | integer   | not null fk (users.id)    |
| content      | string    | not null                  |
| title        | string    | not null                  |
| created_at   | datetime  | default: current datetime |
| updated_at   | datetime  | default: current datetime |

> ## Notes Relationships
> * Many-to-One: A note belongs to a user (referenced by the user_id in the "users" table).

