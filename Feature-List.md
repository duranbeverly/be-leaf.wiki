# Feature List 

## 1.  New account creation, login, log out, guest/demo login, edit user profile 
* Users can sign up, log in, log out, and edit their user profile.
* Users can use a demo login to try the site.
* Users can't use certain features without logging in (like reviews and favorites).
* Logged in users and logged out users are directed to the index of all plants

## 2. Plants
* View All Plants: Users, whether logged in or not, can browse all plants on the index page.
* Navigation: Users can access different plant categories (all plants, giant plants, pet-friendly plants) through the sub-navigation bar.
* Plant Details: Users can view the details of a specific plant on the product/:productname/ page.
* Create a plant listing 
* Edit a plant listing 
* Delete a plant listing 

## 3. Cart
* View Cart: Users can see the contents of their cart by clicking on the cart icon, opening a modal that displays the items.
* Add to Cart: From a plant's details page, users can add the plant to their cart.
* Edit Cart Items: Users can modify the quantity of items in their cart.
* Delete from Cart: Users can remove items from their cart through the checkout cart modal.

## 4. Reviews
* Create Review: Logged-in users can leave reviews for plants by clicking on the "Leave a Review" button on the /reviews/ page or the plant detail page (/review).
* Review Images: Users can post an image along with their review.
* View All Reviews: Logged-in users can view all reviews with images on the /reviews/ page.
* Edit Review: Logged-in users can edit their own plant reviews either from the /reviews/ page or their account page (/myaccount/).
* Delete Review: Logged-in users can delete their own plant reviews from the /reviews/ page or their account page (/myaccount/).
 
## 5. Favorites 
* View Favorites: Logged-in users can view their list of favorite plants on the /myaccount/ page. Each plant is displayed with its name and image.
* Add to Favorites: Users can add a plant to their favorites list by clicking the "Add to Favorites" button on the plant's detail page. The button changes to "Remove from Favorites" after adding the plant.
* Remove from Favorites: Users can remove a plant from their favorites list by clicking the "Remove from Favorites" button on the plant's detail page or the /favorites page.

# Bonus Features 
## 6. AWS 
* When adding a review, logged in users can upload a picture that will get uploaded to AWS 
* When creating a user you can upload a picture 
## 8. Search 
* Search for any plant from the shop page through a backend fetch 