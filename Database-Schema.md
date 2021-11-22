![Table Diagram](https://github.com/EricGartner47/QuoraClone-GroupProject/blob/main/images/db.png)

[db.io](https://dbdiagram.io/d/618db1c402cf5d186b522321)

Users
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| username      | string        | not null, unique          |
| email         | string        | not null, indexed, unique |
| hashedPassword| string.binary | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

Topics
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| topic         | string        | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

Questions
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| title         | string        | not null                  |
| description   | text          | not null                  |
| topicId       | integer       | not null, FK              |
| userId        | integer       | not null, FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `topicId` references `topics` table

Answers
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| content       | text          | not null                  |
| questionId    | integer       | not null, FK              |
| userId        | integer       | not null, FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `questionId` references `questions` table
* `userId` references `users` table

Comments
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| content       | text          | not null                  |
| answerId      | integer       | not null, FK              |
| userId        | integer       | not null, FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `answerId` references `answers` table
* `userId` references `users` table

Bonus: Comments on Comments
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| content       | text          | not null                  |
| commentId     | integer       | not null, FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `commentId` references `comments` table

Bonus: Upvotes
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| questionsId   | integer       | not null, FK              |
| usersId       | integer       | not null, FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `questionsId` references `questions` table
* `usersId` references `users` table

Bonus: Downvotes
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| questionsId   | integer       | not null, FK              |
| usersId       | integer       | not null, FK              |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
* `questionsId` references `questions` table
* `usersId` references `users` table