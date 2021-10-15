# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.
- [ ] Create route for sign up form
- [ ] Create pug template for sign up form
  - [ ] Has first name, last name, username, email, password, and confirm password fields
  - [ ] Has login button
  - [ ] Has submit button
  - [ ] Has demo user button
- [ ] Create CSS for sign up pug template
- [ ] Automatically logs in user and redirects to home page after submit
- [ ] Keeps user logged in until log out button is clicked
- [ ] Alert user of invalid input
- [ ] Auto populate form fields with valid user inputs

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the log in form.
        * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log in form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.



### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the login page.
      * So that I can easily back in to use the website.


## Questions 
### Create questions
* As a logged in user, I want to be able to post questions.
  * When I'm on the /questions/new-question page:
    * I can write and submit a new question
      * I can select a category to post to.
### View questions
* As a user/guest, I want to be able to view questions.
  * When I'm on the /questions page: 
    * I can view all posts ordered chronologically (from newest to oldest).
  * So that I can be caught up on all of the questions.
### Edit/update questions
* As a logged in user, I want to be able to edit my post(s).
  * When I'm on the /questions page, I can edit/update my question by /questions/:id.
  * So that I can make changes to my posts if there are any typos.
### Delete questions
* As a logged in user, I want to be able to delete a post.
  * When I'm on the /questions page, I can delete my post by /questions/:id and the questions page will be updated in place without including the deleted question followed by it's answers and comments.
  * So that I can delete content that isn't relevant. 

## Answers
### Create answers
* As a logged in user, I want to be able to write and post answers to questions.
  * When I'm on the /questions/:id/answer page:
    * I can write and submit an answer to the questions with the id specified in the path

### View answers
* As a logged in user, I want to be able to view my answers to questions.
  * When I'm on the /answers/:id page:
    * I can view the specified answer 

### Edit/update answers
* As a logged in user, I want to be able to edit answers I've previously posted to questions.
  * When I'm on the /answers/:id/edit page:
    * I can write and update the answer specified in the path

### Delete answers
* As a logged in user, I want to be able to delete answers I've previously posted to questions.
  * When I'm on the /answers/:id/delete page:
    * I can delete the answer specified in the path

## Comments 
### Create comments
 * As a logged in user, I want to be able to post comments.
  * When I'm on the /new-comment page:
    * I can write and submit a new comment.
      * I can select a answer to comment/post to.
### View answers/comments
 * As a logged in user, I want to be able to get comments.
  * When I'm on the /comments page:
    * I can view a comments.
      * I can select a comment to get/view.
### Edit/update comments
  * As a logged in user, I want to be able to update/edit comments.
    * When I'm on the /comments/:id/edit page:
      * I can select and edit/update a comments.
### Delete comments
  * As a logged in user, I want to be able to delete comments.
    * When I'm on the /comments/:id/delete page:
      * I can select and delete comments.


## Search
* As a logged in user, I want to be able to search using keywords for questions.
  * When I'm on the /questions/search (or all the pages depending) page:
    * I can views a list of questions including the keyword entered into the search box

## Filter 
* As a logged in user, I want to be able to filter questions by topic using a sidebar.
  * When I'm on the home page or any of the filtered pages:
    * I can views a list of questions that belong to the filtered category.


