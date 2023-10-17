# **Database Schema Diagram**

![image](https://github.com/lypark5/capProject/assets/109641908/5cb63d7b-dc9f-4b8c-b9b5-ac6dc0396650)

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

## `bookmarks`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| userId            | integer   | not null, foreign key     |
| recipeId          | integer   | not null, foreign key     |

* `userId` references `users` table
* `recipeId` references `recipes` table
