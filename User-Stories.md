# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a landing page.
      * So that I can easily log out to keep my information secure.

## Shops

### Create a Shop

* As a logged in user, I want to be able to create a shop where I can sell my products.
 * When I am logged in, there is a shop manager icon in the navbar that I can click that takes me to a '/shops/:shop-id' page.
   * If I have not yet set up a shop, there is a button on this page labeled "Get Started" that prompts a modal with a form that lets me create my shop.
   * Upon form submission, the modal closes and my new shop details are visible.
     * Now I am able to personalize my shop and list the products I'd like to sell.

### Viewing Shops

 * As a logged in or logged out user I want to be able to view the shop details including a list of products offered for purchase at '/shops/:shop-id'
   * I am able to navigate to this page when I click on the shop name when I'm on the `/products/:product_id` page.
     * This lets me see all the products offered from a shop that I like.
 
### Updating a Shop

 * As a logged in user and owner of a shop, I want to be able to update my shop information including name and description.
  * When I'm on the '/shops/:shop-id' page of the shop that I own, there will be a button I can click that will prompt the opening of a modal with an update form.
    * This lets me change details about my shop to help market my products.

### Deleting a Shop
 * As a logged in user and owner of a shop, I want to be able to delete my shop and all associated data.
  * When I'm on the '/shops/:shop-id' page of the shop that I own, there will be a button I can click that will delete all information about my shop
   * This lets me delete my shop when I no longer wish to sell on EverEtsy.


## Products

### Create Products

* As a logged in user, I want to be able to post new products in my shop.
  * When I'm on the '/shops/:shop-id' page of a shop that I own, there will be a link to a `/new-product` page.
    * Here I can fill out a form with a name for my product, a price, and a product description. I can also upload a product image.
      * So that I can add my product to my online shop and it can be viewed and purchased by others.

### Viewing Products

* As a logged in _or_ logged out user, I want to be able to view a selection of products offered on EverEtsy.
  * When I'm on the `/` page:
    * I can view a selection of products displayed as tiles. Each tile will display a project image, price, and shop name.
    * When I'm on the '/shops/:shop-id' page of a shop that I do not own I will also be able to view a selection of product tiles.
      * So that I can see a display of products for sale.

* As a logged in _or_ logged out user, I want to be able to view product details.
  * When I'm on the `/products/:product_id` page:
    * I can view details about the product, including price and description, and select the product to add to my shopping cart.
      * So that I can decide if I'd like to purchase the product based on more details than are offered on the landing page.

### Updating Products

* As a logged in user, I want to be able to edit the products offered by my store by clicking an Edit button that appears next to products on the '/shops/:shop-id' page of a shop that I own.
    * I can click "Edit" to make permanent changes to products I have posted.
      * So that I can fix any errors I make when posting my products.

### Deleting Products

* As a logged in user, I want to be able to delete my product listings by clicking a Delete button that appears next to products on the '/shops/:shop-id' page of a shop that I own.
      * So that when I want to remove an item from my shop, I can easily delete it.

## Shops

## Shopping Cart