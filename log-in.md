The Login page allows existing users to access their accounts on The Shirt Gallery website. Upon successful login, users add items to their cart, and complete purchases.

Features
User-friendly login form
Validation for required fields
Secure password handling
Integration with the database to authenticate user credentials
Redirects to the previous page before login
Form Fields
The Login form collects the following information from the user:

Username - The username associated with the user's account.
Password - The user's account password.

Validation
Client-Side: Basic HTML5 validation ensures all required fields are filled.
Server-Side: PHP validation ensures the email and password are sanitized and checks for valid credentials.

Usage
Navigate to the Login page.
Fill in the required fields: email and password.
Click the "Login" button to submit the form.
Upon successful authentication, you will be redirected to the page you were on before login or to the homepage.
Error Handling
If the login process encounters any errors, appropriate messages will be displayed to guide the user. Examples include:

Invalid email or password
No user found with the provided email
Database connection errors