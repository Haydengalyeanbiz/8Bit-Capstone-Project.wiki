# **Users**
### **Sign Up**
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.
### **Log in**
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the _/login_ page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### **Demo User**
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the _/signup_ and _/login_ pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the _/signup_ or _/login_ pages:
     * I can click on a Demo User button to log me in and allow me access as a normal user.
       * So that I can test the site's features and functionality without needing to stop and enter credentials.
### **Log Out**
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
       * So that I can easily log out to keep my information secure.
# **1. Listings**
### **Create Listings**
* As a logged in user, I want to be able to CREATE a new lisitng.
  * When I'm on the _/new-listing_ page:
    * I can write and submit a new listing.
      * So that my lisitng can be shown with all other listings.
### **Viewing Listing**
* As a logged in or logged out user, I want to be able to view a selection of the most recent lisitngs.
  * When I'm on the _/lisitngs_ page:
    * I can view the ten most recently posted listings.
      * So that I can read and interact with the thoughts and memes of my friends.
* As a logged in or logged out user, I want to be able to view a specific lisitng and its associated LisitngReviews and LisitngLikes.

  * When I'm on the _/lisitngs/:id_ page:
    * I can view the content of the FauxTweet, as well as the associated ListingComments and ListingLikes.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the FauxComments.
### **Updating Listing**
* As a logged in user, I want to be able to edit my Lisitng by clicking an Edit button associated with the Listing anywhere that Listing appears.
  * When I'm on the _/lisitngs_, _/lisitngs/:id_, or _/users/:id/listing_ pages:
    * I can click "Edit" to make permanent changes to Listing I have posted.
      * So that I can fix any errors I make in my Listing.
### **Deleting Listings**
* As a logged in user, I want to be able to delete my FauxTweets by clicking a Delete button associated with the FauxTweet anywhere that FauxTweet appears.
  * When I'm on the _/listings_, _/listings/:id_, or _/users/:id/listings_ pages:
    * I can click "Delete" to permanently delete a listing I have posted.
      * So that when I realize something is no longer for sale or out of stock I can remove the lisitng.
# **2. Reviews**
### **Create Reviews**
* As a logged in user, I want to be able to post new reviews.
  * When I'm on the _/lisitngs_ page:
    * I should be able to click on the "create review" button.
    * I can write and submit a new review on a listing.
      * So that I can share my review with anyone about that listing.
### **Viewing Reviews**
* As a logged in or logged out user, I want to be able to view a selection of the most recent reviews on a listing.
  * When I'm on the _/listings_ page:
    * I can view the ten most recently posted reviews.
      * So that I can read and determine if the product listing is a good purchase.
### **Updating Reviews**
* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the listing.
  * When I'm on the _/listings/:id_, or _/users/:id/litings_ pages:
    * I can click "Edit" to make permanent changes to reviews that I have posted.
      * So that I can fix any errors I make in my reviews.
### **Deleting Comments**
* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the listing.
  * When I'm on the /listings/:id, or /users/:id/listings pages:
    * I can click "Delete" to permanently delete a review I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
