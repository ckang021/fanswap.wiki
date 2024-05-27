# User Stories 📚

## Users 👥

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a laid-out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like a button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via a log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## Products 👕

### View all products

* As a logged-in user or visitor, I should be able to see all products listed from various users for purchase.
  * Route: `/`
    * Show all listings.

* As a logged-in user or visitor, be able to see the details of a product.
  * Route: `/:product_id`
    * Show a listing, including details and reviews.

* As a logged-in user, I should be able to see all the listings of products I posted.
  * Route: `/current`
    * Show all product listings owned by current user.

### Create a product

* As a logged-in user, I should be able to create my own product listing.
  * Route: `/`
    * Create/submit a new product. Upon submission, redirect to the newly created product details page at `/:product_id`.

### Update a product

* As a logged-in user, be able to edit/update owned product listings.
  * Route: `/:product_id/edit`
    * Update details of a product owned by me. Upon submission, I should be redirected to the updated product details page at `/:product_id`.

### Delete a product

* As a logged-in user, I should be able to delete any of my owned product listings.
  * Route: `/:product_id`
    * Delete a product owned by me. Upon deletion, redirect the page to a listing of all the products owned by me at `/current`.

## Reviews ⭐️

### View reviews

* As a logged-in user or visitor, I should be able to see all the reviews of a product.
  * Route: `/:product_id/reviews`
    * Show all reviews of the product listing.

### Create review

* As a logged-in user, be able to create/submit a review of a product.
  * Route: `/:product_id/reviews`
    * Create and post a review, including a rating, of a product not owned by the current user.

### Update review

* As a logged-in user, be able to edit/update reviews.
  * Route: `/:product_id/reviews`
    * Update a review and its rating posted by the current user.

### Delete review

* As a logged-in user, be able to delete reviews.
  * Route: `/:product_id/reviews`
    * Delete a review and its rating posted by the current user.

## Product Images 📸

### View Images
* Logged-in or visiting users can view images of the specific product from that product page and can also see the preview image when searching for varying products.
 * Route: `/:product_id`

### Create Images 
* Logged in users who own the product listing can create images to be displayed on their product landing page via AWS.
* Utilizing AWS, they can submit a file to the product form page to be added to the product page.
* Images will appear at the top of the product page for users to see right away.
* If I am not the owner of this product listing, I will not have any access to edit the product details page.
 * Route: `/:product_id`

### Remove Images
* Logged-in users who own the product can remove any images that may seem uncorrelated to that product.
* If I am the owner of the product listing, I should be able to see a edit product button.
* In doing so, I can see the images that are already uploaded and would just need to delete them. 
* Once I click done, the images I deleted should be gone on the product detials page.
 * Route: `/:product_id/image_id`

