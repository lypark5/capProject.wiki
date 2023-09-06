# **Database Schema Diagram**

![image (1)](https://github.com/lypark5/capProject/assets/109641908/f03d8464-3a28-46b6-918d-e502a82f3240)

# **Database Schema**

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |

| firstName         | string    | not null                  |
| lastName          | string    | not null                  |
| username          | string    | not null                  |
| profilePic        | string    | not null                  |
| hashedPassword    | string    | not null                  |
| email             | string    | not null, indexed, unique |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

## `recipes`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| userId            | integer   | not null, foreign key     |
| url               | string    | not null                  |
| foodName          | string    | not null                  |
| description       | string    | not null                  |
| ingredients       | string    | not null                  |
| instructions      | string    | not null                  |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

* `userId` references `users` table

## `comments`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| userId            | integer   | not null, foreign key     |
| recipeId          | integer   | not null, foreign key     |
| comment           | string    | not null,                 |
| commentPic        | string    |                           |
| created_at        | datetime  | not null                  |
| updated_at        | datetime  | not null                  |

* `userId` references `users` table
* `recipeId` references `recipes` table
