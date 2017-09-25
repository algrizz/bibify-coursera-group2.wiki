# Functional Checklist

## Database dump
* (x) Is the database accessible at https://domain.com/dbdump?
* (x) Is the database sent encrypted?

## Login/Logout
* (x) Can an existing user log in? 
* (x) Can a logged-in user log out?
* (x) Does the two-way authentication work?
* (x) (optional) Is a user with a valid cookie redirected to mailbox.html?
* (x) (optional) Is a user with an invalid cookie redirected to index.html?
* (x) (optional) Are bad login attempts handled? (max retries, delay until next attempt, etc.)

## Register
* (x) Can a non-logged-in user register?
* (x) Is a logged-in user prevented from registering?
* (x) (optional) Are password suggestion given?

## Read Messages
* (x) Can a logged-in user read his messages?
* (x) Can a logged-in user read the messages he sent?
* (x) Is a user logged-in or not prevented from reading other user's messages?
* (x) Is a user not logged-in prevented from reading any messages?
* (x) (optional) Can a logged-in user filter the messages?
* (x) (optional) Can anyone read public messages?

## Send Messages
* (x) Can a logged-in user send a new message to other user?
* (x) Can a logged-in user send a new message to himself?
* (x) (optional) Can a logged-in user send a new message to public?
* (x) Is a not logged-in user prevented from sending messages?
* (x) (optional) Is a notification sent to the recipient when a new message is received?

# Security Checklist

## Client Side

### Login/Register
* (x) Are forms input fields validated?
* (x) Is the username checked against the blacklisted and existing users?
* (x) Are password checked for minimum/maximum length?
    + (x) (optional) Are passwords checked against a list of known bad passwords?

### Messaging
* (x) Is recipient checked against existing users (without the blacklisted ones)?
* (x) Is the subject checked for conformance (maximum length, only string, etc.)?
* (x) Is the body of the message sanitized (encoded)?

## Server Side

### Session Management
* (x) Are cookies generated appropriately? (HttpOnly, Max-Age, etc.)
* (x) Are session tokens generated appropriately? (256-bits random key)
* (x) Are session tokens stored in the database?
    + (x) (optional) Are additional parameters stored alongside the token and user id?
* (x) Are received cookies checked against the stored session tokens?
* (x) (optional) Are session tokens renewed and old ones revoked?

### Database Management
* (x) Is the database encrypted?
    + (x) Is the database key well protected?
* (x) Are requests to the database inputs validated?
    + (x) Do these checks include validating the user is allowed to perform the action?
* (x) Are the messages/users/sessions stored in different databases/tables?

# Privacy Checklist
* (x) Are the Terms and Conditions and Privacy Policy given at register time?
* (x) Are the Terms and Conditions and Privacy Policy easily accessible from the website? (e.g. footer)
* (x) Are the Terms and Conditions and Privacy Policy easy to read and understand?