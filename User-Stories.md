# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, phone number, city, and preferred password on a clearly laid out form.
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
    * I can log out of my account and be redirected to a search bar page that also displays 3 taskers.
      * So that I can easily log out to keep my information secure.


# Bookings 

## Create a booking
* As a logged in user, I want to be able to book a tasker.
  * When I'm on the `/` page:
    * I can search for taskers.
      * So that I can book any taskers that are available.
        * I will go to the taskers page, and if they are available, I can book them.

## Viewing Tasks
* As a logged in user, I want to be able to view a selection of Taskers.
  * When I'm on the `/` page:
    * I can view the search bar as well as a list of recommended and popular taskers.
      * So that I can read and interact with the taskers to decide who to hire for the specific task.
    * I can also view the taskers star rating.


* As a logged out user, I want to be able to view the home page with a search bar as well as different available taskers.
  * When I'm on the `/` page:
    * I can view the search bar as well as the taskers.
    * I can view a home page with tiles that show different categories as well as a price range. 
    * I can view popular taskers

## Updating booking

* As a logged in user, I want to be able to edit my bookings by clicking an Edit button associated with the booked task anywhere that the booked task appears.
  * When I'm on the `/bookings/all` page:
    * I can click "Edit" to make permanent changes to booking I have booked.
      * So that I can change duration, and details I make in my booking.

## Delete Booking

* As a logged in user, I want to be able to delete my booked task by clicking a Delete button associated with the service on the `/bookings/all`.
  * When I'm on the `/bookings/all`  pages:
    * I can click "Delete" to permanently delete a booking I have created.
    * A modal will show up to confirm the delete.
      * So that when I realize I booked a tasker I didn't mean to I can cancel the booking.

#Reviews

## Create a Review
* As a logged in user, I want to be able to create a review for a task that was completed.
  * When I'm on the `/taskers/:taskerId` page:
    * I can create a review for the tasker if I have booked them before
      * Post a review button will be on my bookings and the page for the tasker that I booked.
      * Post Review will not appear if I am not a logged in user or if I never booked the tasker before or If I left a review already.

## Read my Reviews
* As a logged in user, I want to be able to read my reviews.
  * When I'm on the `/reviews` page:
    * I will be able to see all of my reviews that I had made for taskers
   
## Update a Review
* As a logged in user, I want to be able to update my reviews.
  * When I'm on the `/reviews/:reviewId` page:
    * I can click update and a modal will appear so I can update the review text and star rating.

## Delete a Review 
* As a logged in user, I want to be able to delete my reviews.
  * When I'm on the `/reviews/:reviewId` page:
    * I can click delete and a modal will appear so I can confirm my delete


# Billing
## Create a new debit/credit card
  * As a logged in user, I want to be able to add my credit/debit card info.
    * When I'm on the `/billing/new` page:
      * I can add my billing information and credit card details when I click "create"

## Read my Card details
  * As a logged in user, I can look at my billing information and card details I added
    * When I'm on the `/billing` page: 
      * And I do not have any cards added. I will see a link to add my card
        * This links to `/billing/new`
      * If I have cards added already: 
        * I can view a list of cards that have been added to my account that displays:
          * The card owners full name, last 4 digits of card number

## Delete my Card details
  * As a logged in user, I can delete cards that have I added
    * When I'm on the `/billing` page: 
      * I can delete a list of cards that have been added to my account:
        * I can click delete and a modal will appear so I can confirm my delete


#Search
## Create search
  * The search bar will create a search query for taskers bio, email, city, phone number
  * The search bar will create a search query for tasks category and description
  * If results are found the search will return as a tasker's tile with full name, bio, email, city, phone number, profile image, as well as task category and description
    * The search keyword will be highlighted in the results that populate
      * If it does not find any results by keyword, it will display a message, "No results found."

## Update Search
  * A user can add/update keywords to the search

