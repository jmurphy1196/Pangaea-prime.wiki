## Sign Up

**As an unregistered and unauthorized user:**
- I wish to register on the website using a sign-up form.

**When I navigate to the `/signup` page:**
- I want the capability to input my email, username, date of birth, and chosen password in an intuitive form.
- Upon successful registration, I expect the website to automatically log me in, allowing me to fully utilize the site's features.

**If I input incorrect data into the sign-up form:**
- I want the website to highlight the validation errors and retain my correct entries (excluding the password).
- This ensures I can reattempt registration without re-entering the valid information.


## Log In

**As a registered but unauthorized user:**
- I wish to access the website using a log-in form.

**When I navigate to the `/login` page:**
- I want the capability to input my email and password in an intuitive form.
- Upon successful authentication, I expect the website to log me in, allowing me to fully utilize the site's features.

**If I input incorrect data into the log-in form:**
- I want the website to highlight the validation errors and retain my correct entries (excluding the password).
- I want the website to validate potential errors before submitting the request to the backend. 
- This ensures I can reattempt logging in without re-entering the valid information.

## Demo User

**As an unregistered and unauthorized user:**
- I desire a prominent and easily accessible "Demo User" button on both the `/signup` and `/login` pages, enabling me to explore the site as a guest without the need for registration or authentication.

**When I'm on either the `/signup` or `/login` pages:**
- I should be able to click on the "Demo User" button, which will grant me access as a standard user.
- This allows me to evaluate the site's features and functionalities without the interruption of entering credentials.

## Log Out

**As a logged-in user:**
- I want a readily accessible "Log Out" button on the navigation bar to facilitate my logging out.

**While on any page of the site:**
- I should be able to click the "Log Out" button, which will log me out and redirect me to the product landing page.
- This ensures I can effortlessly log out, maintaining the security of my information.



## Create Products

**As a logged-in vendor:**
- I want to be able to list new products for sale.

**When I'm on the `/new-product` page:**
- I can input product details and submit a new product listing.
- This allows me to showcase and sell my items to potential customers.


## Updating Products

**As a logged-in user:**
- I want to be able to modify my product listings by clicking an "Edit" button associated with the product wherever that product appears.

**When I'm on the `/products`, `/products/:id`, or `/vendors/:id/products` pages:**
- I can click "Edit" to make permanent changes to products I have listed.
- This allows me to correct any inaccuracies or update details about my products.

## Deleting Products

**As a logged-in vendor:**
- I want to be able to remove my product listings by clicking a "Delete" button associated with the product wherever that product appears.

**When I'm on the `/products`, `/products/:id`, or `/vendors/:id/products` pages:**
- I can click "Delete" to permanently remove a product I have listed.
- This ensures that if I decide a product should no longer be available for sale, I can easily take it off the platform.


## Viewing Cart

**As a logged-in user:**
- I want to be able to view all the products I've added to my cart.

**When I'm on the `/cart` page:**
- I can see a list of products I've added, their quantities, and the total price.
- This allows me to review my potential purchases before checking out.

---

## Editing Products in Cart

**As a logged-in user:**
- I want to be able to modify the quantity or remove products from my cart.

**When I'm on the `/cart` page:**
- I can adjust the quantity of a product or click "Remove" to delete a product from my cart.
- This ensures I have full control over the items I wish to purchase and can make adjustments as needed.

