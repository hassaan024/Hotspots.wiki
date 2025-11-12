## User Story: As a new user, I can create an account by providing a username and password on the Sign Up page.

## Overview
* SignUpPage is a React Native screen that allows new users to register for the app. It collects a username, password, and confirmation password, validates input, and creates a new account by sending the data to the backend API.

## Purpose
* Provide a clear and simple onboarding experience for new users.
* Validate credentials before sending to the backend.
* Allow seamless transition to the login flow after successful registration.

## Data Handling
* Sends POST request to /api/users/signup using the signupUser function in components/api.js.
* Expected request: { username, password }
* Expected response: success message or newly created user object.
* Displays inline validation and error messages for invalid inputs or duplicate usernames.

## User Interface:
* Fields:
**Username
**Password
**Confirm Password

* Buttons:
**Create Account (disabled until form is valid)
**Back to Login (navigates to LoginPage)
*Matches dark / glossy theme consistent with LoginPage.

## Navigation:
* From LoginPage → SignUpPage via “Don’t have an account? Sign up” link.
* After successful signup → either auto-login or redirect back to Login with success banner.
