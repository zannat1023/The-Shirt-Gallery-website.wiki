The Sign-Up page allows new users to create an account on The Shirt Gallery website. Registered users can then log in, browse products, add items to their cart, and complete purchases.

Features
User-friendly registration form
Validation for required fields
Secure password handling
Integration with the database to store user information
Form Fields
The Sign-Up form collects the following information from the user:

Username - A unique identifier for the user.
Email - User's email address for communication and login purposes.
Password - A secure password for account protection.
Confirm Password - Ensures the user correctly entered the password.
address - stores the user's address for future use.

Validation
Client-Side: Basic HTML5 validation ensures all required fields are filled.
Server-Side: PHP validation ensures that passwords match and sanitizes input to prevent SQL injection.

Usage
Navigate to the Sign-Up page.
Fill in the required fields: username, email, password, and confirm password.
Click the "Sign Up" button to submit the form.
Upon successful registration, you will be redirected to the login page to log in with your new credentials.
Error Handling
If the registration process encounters any errors, appropriate messages will be displayed to guide the user. Examples include:

Username already taken
Passwords do not match
Database connection errors
By following this structure, the Sign-Up page ensures a smooth and secure registration process for new users.





