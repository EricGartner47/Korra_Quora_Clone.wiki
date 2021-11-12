# API Routes
***
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Answers
***
* A logged in user may update an answer or delete one of their own answers without causing a refresh/redirect.
  * `PUT/PATCH /api/questions/:id/answer`
  * `DELETE /api/questions/:id/answer`

## Comments
***
* A logged in user may update a comment or delete one of their own comments without causing a refresh/redirect.
  * `PUT/PATCH /api/questions/:id/comment`
  * `DELETE /api/questions/:id/comment`

