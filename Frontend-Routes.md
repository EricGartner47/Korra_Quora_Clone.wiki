User-facing routes

***
`/`
***
This is the splash page where a user can log in or sign up. This page will display a log in/sign up form. If the user is not logged in or signed up, a modal will pop up asking the user to login or sign up. 

* `GET /`
* `POST /login`
* `POST /sign-up`

***
`/questions`
***
This page displays the ten most recent questions, as well as a navigation bar where the user can search questions by topic. Additionally, there will be a login/signup or a logout button _if the user is logged in._ Each question has an update and a delete button _if it belongs to the currently logged in user._ The update button will redirect the user to the `/questions/:id/edit` page. Logged in users can upvote or downvote questions on this page. Finally, a logged in user can click a button that will redirect the user to `/questions/create` to post a new question via a form. 

* `GET /questions`

***
`/questions/:id`
***
This page displays an individual question with associated answers and votes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the question, the page also displays an update and a delete button. The update button will redirect the user to the `/questions/:id/edit` page. 

* `GET /questions/:id`
* `POST /questions/:id/delete`

***
`/questions/:id/edit`
***
This page displays an individual question, as well as a navigation bar and a logout button _because a user cannot edit a question unless he/she owns the question and is logged in._ 

* `PUT /questions/:id/edit`

***
`/questions/create`
***
This page allows a user to post an question via a form. Additionally, there will be a logout button. 

* `POST /questions/create`

***
`/questions/:id/answers`
***
This page allows a user to post an answer to a question via a form. Additionally, there will be a logout button. 

* `POST /questions/:id/answers`

***
This page displays an individual answer, as well as a navigation bar and a logout button _because a user cannot edit a question unless he/she owns the question and is logged in._ 

* `PUT /answers/:id/edit`

***
`/answers/:id/comments`
***
This page allows a user to post an comment to an answer via a form. Additionally, there will be a logout button. 

* `POST /answers/:id/comments`
***
This page allows a user to post an search to find questions. Additionally, there will be a logout button. 

* `POST /search`
