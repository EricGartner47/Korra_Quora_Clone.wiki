# API Routes
***
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Answers
***
* A logged in user may create an answer, update an answer, or delete one of their own answers without causing a refresh/redirect.
  * `POST /api/questions/:id/answer`
  * `PUT/PATCH /api/questions/:id/answer`
  * `DELETE /api/questions/:id/answer`

## Comments
***
* A logged in user may create a comment, update a comment, or delete one of their own comments without causing a refresh/redirect.
  * `POST /api/questions/:id/comment`
  * `PUT/PATCH /api/questions/:id/comment`
  * `DELETE /api/questions/:id/comment`

## Questions
***
* A logged in user may create a question and delete one of their own questions without causing a refresh/redirect.
  * `POST /api/questions`
  * `DELETE /api/questions/:id`

