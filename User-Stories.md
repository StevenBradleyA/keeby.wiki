## **Sign up**

As a new user, I would like to be able to make a new account. I would like to see a `Sign Up` button which allows me to fill out my information.

On a `Sign Up` modal:
* I would like to see styled fields for a:
     * username, email, first name, last name, password, daily driver keyboard, keycaps, switches 
* For a successful signup I would like to be automatically logged in and redirected to the homepage.
* For a unsuccessful signup I would like to see an error message on the form telling me how to fix the errors.
* Upon successful sign up and subsequent login, I would like to see a profile icon instead of a “Sign Up” button.
***

## **Login**

As an existing user that is currently signed out, I should be able to clearly see a “Login” button which leads to a login modal.
On the login page:
* Should contain styled fields for login email and password.
* Successful login should redirect to the home page, where the user should see their workspace(s).
* Unsuccessful login should render descriptive errors on the form that clearly informs the user how to fix their errors.
* Upon successful login, the user should no longer see the “Login” button.
* There should be an option on the form to continue as a Demo User.
***
## **Logout**

A signed in user should clearly see a Logout button which prompts a warning if the user really wants to logout.
* The button should not be visible to non-logged-in users.
***


## **Full Feature: Listings**

The user will be able to see all listings. Once logged in, the user will be able to click a button that opens a modal allowing them to create a listing 
Listings  
* Create a listing.
* Read all of the listings.
* Edit their own listing name/price. 
* Delete their listing. 
***


## **Full Feature: Comments**

As a signed in user I should see a comments on a listing. 
* Create a new comment.
* Read my own and other users comments.
* Edit my own comment, but not other users comments.
* Delete my own comments, but not other users comments.
***

## **Partial Feature: Users**

As a user I should be able to:
* Update user profile information.
* Delete a signed in user.

***
## **Partial Feature: Likes**

Once signed in, the user will be able to like a comment:
* Create a like for a comment. 
* Read all others comment likes. 
* Delete your own like off a comment. 