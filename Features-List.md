## New account creation, log in, log out, and guest/demo login
      * Users can sign up, log in, and log out.
      * Users can use a demo login to try the site.
      * Users can't use certain features without logging 
***

## Product Listings
* Display all products. (GET)
  * All the products should be displayed on the home page.
* Display specific product detail. (GET)
  * When a product is clicked, it should lead the user to another page and show the product's detail.
* Adding a product. (POST)
  * Registered users are able to create and add his/her product's name, description, price, etc to the website for sale.
* Updating a product. (UPDATE)
  * Registered users are able to change the name, description, price, etc of their products.
* Deleting a product. (DELETE)
  * Registered users are able to delete their products and the product that has been deleted will no longer show on the homepage.

***
## Shopping Cart
*  Display all products. (GET)
   * All products that have been added to the shopping cart should display on the shopping cart page with the correct quantity.
*  Adding a product to the shopping cart. (POST)
   * Registered users and unregistered users both are allowed to add items to the shopping carts with the correct quantity and set the default value as 1.
*  Updating the shopping cart. (UPDATE)
   * Users can update the number of items in their shopping cart
*  Deleting a product from the cart. (DELETE)
   * Users can delete any products in the shopping cart by clicking the "remove" button.

***

## Reviews
*  Display reviews. (GET)
   * All the reviews will be displayed under a specific product.
*  Writing reviews. (POST)
   * Users who already bought the product have the access to write a review about the product.
*  Updating reviews. (UPDATE)
   * Users who already post a review can update their own reviews including review content and rating.
*  Deleting reviews. (DELETE)
   * Users are able to delete their own reviews.

***
## Search
*  Display search bar. (GET)
   * A functional search bar will be displayed on the homepage.
*  Searching. (POST)
   * All users will be able to enter the keywords to search for the corresponding products.
*  Updating search. (UPDATE)
   * All users can change and update their search keywords to search different items.

***

## Bonus: Favorites
* Users can set a product as their like, and the product will be added to their "favorites" page.

***
## Bonus: Categories
* Products will be sort into different categories and users are be able to search different products through different category labels.