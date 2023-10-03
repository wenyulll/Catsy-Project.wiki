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
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on  `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Posts.
      * So that I can easily log out to keep my information secure.
## Products
### Create Products
  * As a logged in user, I want to be able to list a new product on the platform so that I can sell it to customers.
    * When I'm on the `/products/new` page:
      * I can fill out a form with product details such as name, description, price, and upload product images.
         * After successfully submitting the form, the product should be visible on the site for customers to purchase.
### Viewing Products
 * As a logged in user, I want to view details of a product so that I can decide whether to purchase it or not.
    * When I'm on the `/products` page:
     * I can see detailed information about the product including name, description, price, seller details, and product images.
### Updating Products
* As a logged in user,I want to be able to update the details of my listed product so that I can make corrections or changes based on customer feedback or other reasons.
  * When I'm on the `/products/update/:id` page:
    * I want to be able to update the details of my listed product so that I can make corrections or changes.
       * I can see a pre-filled form with the current product details.
          * I can make changes to the details and submit the form.
             * Upon successful submission, the updated details are reflected on the product page.
### Deleting Products
 * As a products owner, I want to be able to remove my product listing so that it's no longer available for sale.
    * On the product details page: I can find a "Delete" button or option.
      * On clicking the "Delete" option, I am asked for confirmation.Upon confirming, the product is removed from the listings.
## Reviews

### Create Reviews
* As a customer, I want to leave a review so that I can share my experience with other potential buyers.
  * When I'm on the `/products/views/:id` page:
    * I can find an option to "Write a Review".
      * I can rate the product (e.g., 1-5 stars) and leave a text review.
         * After submitting the review, it becomes visible on the product page under the reviews section
### Viewing Reviews
* As a potential buyer, I want to read reviews of a product so that I can make an informed decision about purchasing it.
  * On the product details page `/products/:id`:
     * I can scroll down to the reviews section and read the reviews left by other customers.
### Updating Reviews
* As a customer who left a review, I want to be able to edit my review so that I can correct or update my feedback.
  * When I'm on the `/views/:id` page:
    * I can find my review and an option to "Edit" it.
      * I can make changes to my rating and text review.
        * Upon submission, the updated review replaces the old one on the product page.
### Deleting Reviews
* As a customer who left a review, I want to be able to delete my review if I choose to.
  * When I'm on the `/views/:id` page:
    * I can find my review and an option to "Delete" it.
      * On clicking "Delete", I am asked for confirmation.
         * Upon confirming, my review is removed from the product page.

# Future Implementation
## Search
* 
  * 
    * 

