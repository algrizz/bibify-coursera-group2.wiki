# Functional Checklist

## Database dump
* ❌ Is the database accessible at https://domain.com/dbdump?
* ❌ Is the database sent encrypted?

## Login/Logout
* ❌ Can an existing user log in? 
* ❌ Can a logged-in user log out?
* ❌ Does the two-way authentication work?
* ❌ (optional) Is a user with a valid cookie redirected to mailbox.html?
* ❌ (optional) Is a user with an invalid cookie redirected to index.html?
* ❌ (optional) Are bad login attempts handled? (max retries, delay until next attempt, etc.)

## Register
* ❌ Can a non-logged-in user register?
* ❌ Is a logged-in user prevented from registering?
* ❌ (optional) Are password suggestion given?

## Read Messages
* ❌ Can a logged-in user read his messages?
* ❌ Can a logged-in user read the messages he sent?
* ❌ Is a user logged-in or not prevented from reading other user's messages?
* ❌ Is a user not logged-in prevented from reading any messages?
* ❌ (optional) Can a logged-in user filter the messages?
* ❌ (optional) Can anyone read public messages?

## Send Messages
* ❌ Can a logged-in user send a new message to other user?
* ❌ Can a logged-in user send a new message to himself?
* ❌ (optional) Can a logged-in user send a new message to public?
* ❌ Is a not logged-in user prevented from sending messages?
* ❌ (optional) Is a notification sent to the recipient when a new message is received?

# Security Checklist

## Client Side

### Login/Register
* ❌ Are forms input fields validated?
* ❌ Is the username checked against the blacklisted and existing users?
* ❌ Are password checked for minimum/maximum length?
    + ❌ (optional) Are passwords checked against a list of known bad passwords?

### Messaging
* ❌ Is recipient checked against existing users (without the blacklisted ones)?
* ❌ Is the subject checked for conformance (maximum length, only string, etc.)?
* ❌ Is the body of the message sanitized (encoded)?

## Server Side

### Session Management
* ❌ Are cookies generated appropriately? (HttpOnly, Max-Age, etc.)
* ❌ Are session tokens generated appropriately? (256-bits random key)
* ❌ Are session tokens stored in the database?
    + ❌ (optional) Are additional parameters stored alongside the token and user id?
* ❌ Are received cookies checked against the stored session tokens?
* ❌ (optional) Are session tokens renewed and old ones revoked?

### Database Management
* ❌ Is the database encrypted?
    + ❌ Is the database key well protected?
* ❌ Are requests to the database inputs validated?
    + ❌ Do these checks include validating the user is allowed to perform the action?
* ❌ Are the messages/users/sessions stored in different databases/tables?

# Privacy Checklist
* ❌ Are the Terms and Conditions and Privacy Policy given at register time?
* ❌ Are the Terms and Conditions and Privacy Policy easily accessible from the website? (e.g. footer)
* ❌ Are the Terms and Conditions and Privacy Policy easy to read and understand?

To ease completion of the checklist, the symbol for a check mark is ✔️ 