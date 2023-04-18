# User Stories

## Users

### Sign Up
* As a site visitor, I want quick access to the "Sign Up" button in the upper right.
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I'm on the /signup page, I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
* As a new user, I want to be able to automatically sign in when I create a new account.
* When I enter invalid data on the sign-up form, I would like the website to inform me of the validations I failed to pass
* After completing and passing all valid data, I would like to be redirected to the main page with all the spots. 


### Log in
* As a site visitor, I want quick access to the "Log In" button in the upper right.
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I enter invalid data on the log-in form, I would like the website to inform me of the validations I failed to pass
* After completing and passing all valid data, I would like to be redirected to the main page with all the spots. 


### Demo User
* Without having to sign-up or log-in, I want to test out the site without trouble
* When I'm on the log-in tap, I can see a "Demo User" button
* I can click on a Demo User button to log me in and allow me access as a normal user.
* I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As an authenticated user, I want to be able to sign out from any page.
* As a logged in user, I can see a log-out button when I click on the profile dropdown button in the upper right.
* As an authenticated user, I want to be able to view my account information from the profile drop-down button.

## Spots

### Create New Spot
* As a logged in user, I want to be able to create a new fishing spot by clicking on the create button in the nav bar
  * When I'm in the `/new` page:
    * I able to see the create form and able to add all required information to create a new spot
    * I would like the website to inform me of the validations I failed to pass.
* As a logged in user, if all validation passes, clicking the "Submit" button will create my new spot.


### Viewing Spots
* As a registered user, when I'm in `/spots` page:
  * I want to be able to view all spots from other users including the one I've created
  * I want to be able to view the spot's name and location above the spot image, and description at the bottom.
* As a registered user, I'm able to click on any spot and will redirected to the `/spots/:id` page:
  * when I'm in the `/spots/:id` page:
    * I want to be able to view the spot's name and location above the spot image, description at the bottom, and the review section on the right side of the image.



### Updating Spots
* As a logged in user, I want to be able to edit my spot by clicking on "Manage spot" in the profile dropdown and be redirected to the manage spot page
  * When I'm in the manage spot page:
     * An edit button will be visible at the bottom of the spot's image associate to the spot
     * When I'm on the edit spot page:
       * The form is populated with my previous data, which  I can fix any errors, and I can click "Edit" to make permanent changes to spot I have posted.

### Deleting Spots
* As a logged in user, I want to be able to delete my spot by clicking on "Manage spot" in the profile dropdown and will be redirected to the manage spot page
   * When I'm in the manage spot page:
     * A delete button will be visible at the bottom of the spot's image associate to the spot

## Reviews


### Creating Reviews
* As a logged in user, I want to be able to post new Reviews.
  * When I'm on the spot detail page:
    * I can write and submit a new Review
      * So that I can share my thoughts of the spot.

### Viewing Review
* As a logged in user, I want to be able to view all Reviews in the spot detail page.
  * When I'm in the spot detail page:
    * I can view all users Reviews for that spot including my own.
    * I can view the most recent review at the top

### Updating Reviews
* As a logged in user, I want to be able to update the review I've created 
  * When I'm in spot details page:
    * Only the review I created will have an edit icon next to it
    * Upon clicking on the edit icon, a modal will pop up with populated data, which I can make changes to
    * I can click "Submit" to make permanent changes to Reviews I have posted

### Deleting Reviews
* As a logged in user, I want to be able to delete the review I've created 
  * When I'm in spot details page:
    * Only the review I created will have a delete icon next to it
    * Upon clicking on the delete icon, a modal will pop up, prompting me if I'm sure I want to delete the review
    * I can click "Submit" to make permanent delete to Reviews I have posted
