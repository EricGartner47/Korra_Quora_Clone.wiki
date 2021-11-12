User-facing routes

***
`/`
***
Log in page
This page display a log in form. If the user is not logged in or signed up, a modal will pop up asking the user to login or signup. 

* `GET /`
* `POST /`
* `POST /sign-up`

***
`/questions`
***
This page displays the ten most recent questions, as well as a navigation bar where the user can search questions by topic. Additionally, there will be a login/signup or a logout button _if the user is logged in._ Each question has an update and a delete button _if it belongs to the currently logged in user._ The update button will redirect the user to the `/questions/:id/edit` page. Logged in users can upvote or downvote questions on this page. Finally, it displays a form with which a logged in user can create a new question. 

* `GET /questions`
* `POST /questions`
* `DELETE /questions/:id`

***
`/questions/:id/edit`
***
This page displays an individual question, as well as a navigation bar and a logout button _because a user cannot edit a question unless he/she owns the question and is logged in._ Additionally, the page will display a delete button. 

* `PUT/PATCH /questions/:id`
* `DELETE /questions/:id` 

***
`/questions/:id`
***
This page displays an individual question with associated answers and votes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the question, the page also displays an update and a delete button. The update button will redirect the user to the `/questions/:id/edit` page. Logged in users can upvote or downvote a question as well as an answer. Logged in users can also post comments to answers, as well as comments on comments to answers. The logged in owners of those comments can update or delete them. 

* `GET /questions/:id`
* `POST /questions/:id/upVotes`
* `DELETE /questions/:id/upVotes` 
* `POST /questions/:id/downVotes`
* `DELETE /questions/:id/downVotes` 
* `POST /questions/:id/answers`
* `DELETE /questions/:id/answers` 
* `POST /questions/:id/comments`
* `DELETE /questions/:id/comments` 
* `POST /questions/:id/comments_on_comments`
* `DELETE /questions/:id/comments_on_comments` 