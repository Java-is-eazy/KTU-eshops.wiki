# ProductForge
## Java-Is-Easy Team members:

* Jonas Prušinskis - front-end dev
* Karolis Krukauskas - front-end dev
* Sandra Tarutytė - back-end dev
* Rokas Marcinkevičius - front-end dev
* Ignas Jonas Kanapinskas - back-end dev

## Project description
ProductForge project, a dynamic online marketplace designed to facilitate the buying and selling of used items and services. Our platform connects sellers and buyers, offering a seamless and secure environment for transactions. Users can list a wide variety of pre-owned products, from electronics and fashion to furniture and books, as well as advertise services such as home repairs, tutoring, and more. With an intuitive interface, secure payement options our e-shop aims to make the process of selling and buying second-hand goods and services efficient, reliable, and enjoyable. Join us in promoting sustainable consumption and connecting with a vibrant community of users!
## Technical description
The app was realised using React library and node-js runtime environment. Project management was done using Jira and team members communicated on Discord.  
Main project technical requirement was to create a fully working website app that functions as an e-shop to sell used products or offer services.  
**Implemented features:**
* Database for storing user created listings
* Main page for showcasing products for sale
* Functionality to easily add products
* Athentication system for creating accounts and logging in
* Admin role and functionality for listing moderation
* Checkout with strype for secure purchases
* And more
## Architecture
The backend of our e-shop application is built using Node.js with the Express framework. It follows a modular structure, where different functionalities are encapsulated within specific modules, enhancing maintainability and scalability.

**Key Components:**
Express Server
Database Interaction
Authentication and Authorization
Email Services
Error Handling

**1. Express Server**
The Express server handles HTTP requests and routes them to the appropriate controllers. Routes are defined to handle various functionalities, including user authentication, item management, and user reporting.

**2. Database Interaction**
We use **MySQL** for our database, with interactions managed through a connection pool. The `controller` module contains all database-related functions, ensuring a clear separation of concerns.

**3. Authentication and Authorization**
User authentication is managed using **JWTs**, with password hashing handled by the **crypto** library. This ensures secure authentication processes.

**4. Email Services**
Our email service handles sending emails for password recovery and other notifications using the `mailer` module. This is crucial for user account management and security.

**5. Error Handling**
We implement robust error handling throughout the application, returning appropriate status codes and messages to clients to ensure a good user experience even when issues arise.

Key Modules

- **Database Controller (`controller.js`)**: Manages all database interactions.
- **Authentication (`authentication/authentication.js`)**: Handles user login, registration, and JWT management.
- **Hashing (`authentication/hashing.js`)**: Provides password hashing functionality.
- **Mailer (`mail/mailer.js`)**: Sends emails to users.
- **Token Management (`authentication/token.js`)**: Generates and verifies JWTs.
- **Server Setup (`setupExpress.js`)**: Configures Express server and routes.

--------
The frontend of this project is built with React, utilizing modern JavaScript features and best practices. It is designed to be modular, scalable, and easy to maintain. Below is a detailed overview of the architecture, including the structure, key components, and technologies used.

**Key Technologies**
* React: For building the user interface.
* React Router: For managing navigation and routing.
* Axios: For making API requests.
* PropTypes: For type-checking of props in components.
* Stripe: For handling payments.
* dotenv: For managing environment variables.


**API Integration**
API requests are handled using TBA. Services for different functionalities (like user authentication, product management) are located in the services directory.

## Testing

## User Documentation
### Authentication
#### Creating an Account
1. Go to the login page on ProductForge.
1. Click on the "Sign Up" button.
1. Fill in the required information
1. Click "Sign up."
#### Logging In
1. Go to the ProductForge login page.
1. Click on the "Log In" button.
1. Enter your registered email and password.
1. Click "Log In.
1. An alert will be displayed, on successful login or invalid credentials
### Browsing Products
#### Search Functionality:
1. Use the search bar at the top of the page to find specific products.
1. Enter keywords related to the product you are looking for.
#### Product Details
1. Click on a product to view its details.
1. On the product page, you will find images, descriptions, specifications and the owner of the product listing.
### Shopping Cart
#### Adding items to shopping cart
You may either add the product to your cart in the product page, or on the homepage from listings.
#### Viewing the Cart
1. Click on the shopping cart icon at the top right corner of the page.
1. Here you can see all the items you have added to your cart.
#### Managing items in your Wishlist
1. Go to main page of ProductForge
2. Pick an item you want
3. Press the heart icon on the product card to toggle the item to and from your wishlist


### Checkout Process
#### Entering Shipping information
1. In the cart, click "Proceed to Checkout."
1. Enter your shipping address and contact information.
1. Click "Continue" to proceed to the payment section.
#### Payment methods
1. Select your preferred payment method: credit card, PayPal, or other available options.
1. Enter the required payment details.


### User Account Management
#### Viewing your profile data
1. Log in to your account.
2. Navigate to "My Profile" link on the header.
3. You can now access your profile information.
#### Reporting Users
1. Open their profile, either by entering their username in the url field, or from a listing.
2. Click on "Report this account"
3. Type in a reason for the report
4. Submit
#### Deleting your account
1. Go to your profile page
2. Press delete account button
3. Confirm the prompt

#### Recover password
1. Go to login page
2. Press the "forgot password?" button
3. Type in the email address of the account
4. Check your email for a recovery URL
5. Confirm your email address and fill in the form for a new password
6. Confirm 
