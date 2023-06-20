**Users**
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

**Goals**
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

**Todos**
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

**Reminders**
| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| id          | integer   | not null, primary key         |
| todo_id     | integer   | not null, fk (Todos.id)       |
| created_at  | timestamp | not null                      |
| updated_at  | timestamp | not null                      |

**DailyPlanner**
| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| id          | integer   | not null, primary key         |
| date        | date      | not null                      |
| created_at  | timestamp | not null                      |
| updated_at  | timestamp | not null                      |

**DailyPlannerSlots**
| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| id                | integer   | not null, primary key         |
| start_time        | time      |                               |
| end_time          | time      |                               |
| daily_planner_id  | integer   | not null fk (DailyPlanner.id) |
| todo_id           | integer   | not null fk (Todos.id)        |
| created_at        | timestamp | not null                      |
| updated_at        | timestamp | not null                      |
