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
### **Viewing FauxTweets**
* As a logged in or logged out user, I want to be able to view a selection of the most recent lisitngs.
  * When I'm on the _/lisitngs_ page:
    * I can view the ten most recently posted FauxTweets.
      * So that I can read and interact with the thoughts and memes of my friends.
* As a logged in or logged out user, I want to be able to view a specific lisitng and its associated LisitngReviews and LisitngLikes.

  * When I'm on the _/lisitngs/:id_ page:
    * I can view the content of the FauxTweet, as well as the associated ListingComments and ListingLikes.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the FauxComments.
### **Updating FauxTweets**
As a logged in user, I want to be able to edit my FauxTweets by clicking an Edit button associated with the FauxTweet anywhere that FauxTweet appears.
When I'm on the /fauxtweets, /fauxtweets/:id, or /users/:id/fauxtweets pages:
I can click "Edit" to make permanent changes to FauxTweets I have posted.
So that I can fix any errors I make in my FauxTweets.
Deleting FauxTweets
As a logged in user, I want to be able to delete my FauxTweets by clicking a Delete button associated with the FauxTweet anywhere that FauxTweet appears.
When I'm on the /fauxtweets, /fauxtweets/:id, or /users/:id/fauxtweets pages:
I can click "Delete" to permanently delete a FauxTweet I have posted.
So that when I realize I shouldn't have publicly said something, I can easily remove it.
2. Comments
Create Comments
As a logged in user, I want to be able to post new comments.
When I'm on the /fauxtweets page:
I should be able to click on the "create comment" button.
I can write and submit a new comment on a FauxTweet.
So that I can share my comments with my friends about that FauxTweet.
Viewing Comments
As a logged in or logged out user, I want to be able to view a selection of the most recent comments on a FauxTweet.
When I'm on the /fauxtweets page:
I can view the ten most recently posted comments.
So that I can read and interact with the thoughts and memes of my friends.
Updating Comments
As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the FauxTweet.
When I'm on the /fauxtweets/:id, or /users/:id/fauxtweets pages:
I can click "Edit" to make permanent changes to comments that I have posted.
So that I can fix any errors I make in my comments.
Deleting Comments
As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the FauxTweet.
When I'm on the /fauxtweets/:id, or /users/:id/fauxtweets pages:
I can click "Delete" to permanently delete a Comment I have posted.
So that when I realize I shouldn't have publicly said something, I can easily remove it.
