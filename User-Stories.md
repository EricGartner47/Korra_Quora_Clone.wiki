# Users
## Sign Up
* As an unregistered User, I want to be able to sign up for the website via a sign up form
  * When I'm on the `/login` page
    * I would like click a button that would display a signup modal
    * I would like to be able to enter my email, username, and password onto that modal 
    * I would like the site to log me in after signing up 
      * So that I can access the site's functionality
  * When I enter invalid data
    * I would the site to inform me of invalid info I entered
      * so that I can try again w/o needing to refill forms I entered valid data into
## Log In
* As a registered User, I want to be able to log in via login form
  * When I'm on the `/login` page
    * I would like to enter my username and password on a form 
    * After successful completion of the login form, I would like to be redirected to the questions page
      * so I can view and post questions
  * When I enter invalid data
    * I would the site to inform me of invalid info I entered
      * so that I can try again w/o needing to refill forms I entered valid data into
## Demo User
* As an unregistered User, I would like an easy to find button to allow me to visit the site as a guest w/o signing up
  * When I'm on the `/signup` or `/login` page
    * I can click on demo user button to log me in and allow me access as a normal user
      * so that I can test the site's features w/o signing up
## Log Out
* As a logged in User, I want to log out via an easy to find log out button on the navigation bar
  * While on any page
    * I can log out of my account and I would like to be redirected to the /login page
      * so that I can easily log out to keep my info secure 
***

# Questions
## Create Question
* As a logged in User, I want to be able to post a question
  * When I'm on the `/questions` page 
    * I can write and submit a new question
      * so that I can share my questions
## View Questions
* As a logged in User, I want to be able to view questions by topic and via the search bar
  * When I'm on the `/questions`
    * I can view the 10 most recent questions
      * so that I can read and interact with most recent questions
## Update Question
* As a logged in User, I want to be able to update a question I posted
  * When I am on the `/questions/:id`
    * I can view the content of the question, as well as the votes
      * so that I can read and update the question
## Delete Question
* As a logged in User, I want to be able to delete a question I posted
  * When I am on the `/questions/:id`
    * I can view the content of the question, as well as the votes
      * so that I can read and I can delete the question
***

# Answers
## Create Answer
* As a logged in User, I want to be able to post an answer
  * When I'm on the `/questions` page 
    * I can write and submit a new question
      * so that I can share my answers
## View Answer
* As a logged in User, I want to be able to view the answers to the question
  * When I'm on the `/questions`
    * I can view the 10 most recent answers
      * so that I can read and interact with most recent answers
## Update Answer
* As a logged in User, I want to be able to update an answer I posted
  * When I am on the `/questions/:id`
    * I can view the content of the answer, as well as the votes
      * so that I can read and update the answer
## Delete Answer
* As a logged in User, I want to be able to delete an answer I posted
  * When I am on the `/questions/:id`
    * I can view the content of the answer, as well as the votes
      * so that I can read and I can delete the answer
