# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, phone number, zip code, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality

  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality.

  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

  * When I'm on either the /signup or /login pages:

    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying categories of tasks I can book.
      * So that I can easily log out to keep my information secure.


# Tasks 

## Create a Task
* As a logged in user, I want to be able to book a service(post?).
  * When I'm on the `/dashboard` page:
    * I can book and search a new service.
      * So that I can complete any tasks that need to be done.

## Viewing Tasks
* As a logged in user, I want to be able to view a selection of Taskers.
  * When I'm on the `/dashboard` page:
    * I can view the search bar as well as a list of recommended and popular taskers.
      * So that I can read and interact with the taskers to decide who to hire for the specific task.
    * I can also view the taskers rating.


* As a logged out user, I want to be able to view the home page with a search bar as well as different available tasks.
  * When I'm on the `/` page:
    * I can view the search bar as well as the tasks.
    * I can view a home page with tiles that show different categories as well as a price range. 
    * I can view popular taskers

## Updating booking

* As a logged in user, I want to be able to edit my bookings by clicking an Edit button associated with the booked task anywhere that the booked task appears.
  * When I'm on the `/dashboard/tasks/:edit` pages:
    * I can click "Edit" to make permanent changes to booking I have booked.
      * So that I can change date, and fix any errors I make in my booking.

## Deleting Task

* As a logged in user, I want to be able to delete my booked task by clicking a Delete button associated with the service on the `/dashboard/tasks/`.
  * When I'm on the `/dashboard/tasks`  pages:
    * I can click "Delete" to permanently delete a booking I have created.
      * So that when I realize I booked a tasker I didn't mean to I can cancel the booking.

#Reviews

## Create a Review
* As a logged in user, I want to be able to create a review for a task that was completed.
  * When I'm on the `/dashboard` page:
    * I can book and search a new service.
      * So that I can complete any tasks that need to be done.
