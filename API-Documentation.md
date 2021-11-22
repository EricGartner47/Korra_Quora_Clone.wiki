# API Routes
***
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Answers
***
* A logged in user can delete one of their own answers without causing a refresh/redirect.
  * `DELETE /questions/:id/answer`
* A logged in user can POST one of their own answers without causing a refresh/redirect.
  * `POST /questions/:id/answer`
## Comments
***
* A logged in user may delete one of their own comments without causing a refresh/redirect.
  * `DELETE /questions/:id/comment`

