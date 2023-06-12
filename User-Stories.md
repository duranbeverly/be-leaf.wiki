# User Stories

## Users 

## Sign up 
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form
 * When I'm on the `/signup` page:
    * I would like to be able to enter my email, first name, last name and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form to see all the plants.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass.
   
### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of login form and redirect to all plant page.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` and `/signup` pagess to allow me to visit the site as a guest without logging in.
  * When I'm on either pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to see a profile icon and I should be able to log out through there.
  * While on any page of the site:
    * I can click on user profile and log out of my account and be redirected to a page displaying all plants.

### Edit details

* As a logged in user, I want to see a profile icon and I should be able to click on it and edit my information.
  * I can edit my profile picture and my username 
    
## Plants

### Viewing Plants 
* As a logged in or logged out user, I want to see all the plants on an index page.
  * While on `/` page
    * I can see a button that says shop plants that takes me to an index of all the plants 
    * I can also see a sub nav bar that has the options all plants, giant plants, pet friendly plants 
  * As a logged in or logged out user on `product/:productname/` 
    * I can see details of that plant 

### Create a Plant listing
* As a logged in user I can create a plant listing
  * by going to `/myaccount` I can select sell a plant to access a form page to enter details of a plant:
    * These details will include giant plant, pet friendly, images, price, bio 
    * The new plant listing should be visible to all users 

### Edit a plant listing
* As a logged in user I can update the plants I have listed for sale by going on `/myaccount` page 
  * I can navigate to the "My Plants" section to view a list of plants I have listed for sale.
  * I can select the specific plant listing I want to edit.
  * This will redirect me to a page where I can modify the information, such as plant type, images, price, and bio.


### Delete a plant listing
* As a logged in user I can delete a plant listing by going to my account homepage and clicking on my plants
  * Deleted plants should not be visible to anyone 

## Cart 

### View what is in my cart 
* From any page I should be able to see what is in my cart by clicking on a cart icon 
  * this should open a modal off to the side that shows me everything in my cart 

### Add to cart 
* From a plant's details I should be able to add to a cart 

### Edit cart items
* I should be able to edit how many of each item is in a cart 

### Delete from cart 
* from the checkout cart modal I should be able to delete anything that is in my cart 

## Reviews 

### Create a review 
* As a logged in user I can review a plant 
  * by going to `/reviews/` I can select leave a review button and leave a review 
  * the button should direct me to /review where I can post an image as well 
* From the the plant detail page I should also be able to leave a review through a button that will take me to the `/review` page 

### View all reviews 
* As a logged in user I can view all reviews 
  * by going to `/reviews/` I can view all reviews with images 

### Edit a review 
* As a logged in user I can edit a review of a plant I made
  * I can either check out all the reviews at `/reviews/` or I can go to my account page and see my reviews at from `/myaccount/`

### Delete a review 
* As a logged in user I can delete a review for a plant 
  * by checking on `/reviews/` I can change my review 
  * I can also check out my reviews in the profile page from `/myaccount/`

## Favorites 

### View favorites
* As a logged in user, I want to be able to view my list of favorite plants.
  *When I'm on my account page at /myaccount/: 
  * I can see a section that displays all the plants I have marked as favorites.
  * Each plant should be represented with its name and an image.
  * I can click on a plant to view its details.

### Create/Select a favorite plant
* As a logged in user, I want to be able to add a plant to my list of favorites.
  * When I'm on a plant's detail page at product/:productname/:
    * I can click on a "Add to Favorites" button to add the plant to my favorites list.
    * After adding the plant, the button should change to "Remove from Favorites" to allow me to remove it later if desired.
    * The plant should be added to my favorites list on my account page.

### Delete a favorite plant from your list 
* As a logged in user, I want to be able to remove a plant from my list of favorites. 
  * When I'm on a plant's detail page at product/:productname/ and the plant is already in my favorites: 
    * I can click on a "Remove from Favorites" button to remove the plant from my favorites list. 
  * When I am on /favorites: 
    * I should see a remove favorites button under each picture/name of a plant 