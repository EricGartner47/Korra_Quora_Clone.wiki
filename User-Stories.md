# Users
## Sign Up
* As an unregistered User, I want to be able to sign up for the website via a sign up form
1. /signup page
- I would like to be able to enter my email, username, and password
- I would like the site to log me in after signing up
2. Invalid data
- I would the site to inform me of invalid info I entered 
## Log In
* As a registered User, I want to be able to log in via login form
1. /login page
- I would like to enter my username and password on a form 
- After I login, I would like to be redirect to the question page 
2. Invalid data
- I would like the site to inform me of invalid info I entered 
## Demo User
* As an unregistered User, I would like to an easy to find and clear button to allow you to visit the site as a guest w/o signing up
1. /signup page
- When entered home/signup, I can click on demo user button to log me in 
## Log Out
* As a logged in User, I want to log out via an easy to find log out button on the nav bar
1. /login page
- I would like to log out of my profile 
***

# Faux Questions
## Create Question
* As a logged in User, I want to be able to post a question
1. /questions/new
- I can write and submit a new question
## View Questions
* As a logged in User, I want to be able to view questions by topic and via the search bar
1. /questions
- when on questions page, I can view the 10 most recent questions
## Update Question
* As a logged in User, I want to be able to update a question I posted
1. /questions/:id
- When I am on my posted question, I can update it 
## Delete Question
* As a logged in User, I want to be able to delete a question I posted
1. /questions/:id
- When I am on my posted question, I can delete it

***

# Faux Answers
## Create Answer
* As a logged in User, I want to be able to post an answer to a posted question
1. /questions/:id
- When I am on a question, I can post an answer
## View Answer
* As a logged in User, I want to be able to view answers from a question
1. /questions/:id
- when I am on a question, I can view all the answers to the question
## Update Answer
* As a logged in User, I want to be able to edit my own answers
1. /questions/:id
- when I am on a question w/ my answer, I can update my answer 
## Delete Answer
* As a logged in User, I want to be able to delete my own answers 
1. /questions/:id
- when I am on a question w/ my answer, I can delete my answer 
