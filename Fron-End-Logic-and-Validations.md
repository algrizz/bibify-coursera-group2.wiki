The fron-end logic and the input validation is very tied to the [UI/UX Design](https://github.com/algrizz/bibify-coursera-group2/wiki/UI-UX-Design) and the back-end logic.

More specifically, the UI will determine the interactions that can be triggered from the logic and can be 

# Sign in

## As an already-registered user I'd like to sign in to my account
* A sign in button should be present when the user is not logged-in. When clicked, it should prompt the sign in dialog
* The user will have to input his username or email (optional -> allow use of both)
    + input validation: check the username has no special characters or if email, that it is a valid email
* The user will have to type his password
    + input validation: convert input to string if not already a string.
* The user will have to click a submit/login button that will trigger the post request 
    + the login data will be sent over HTTPS and as part of the data field of the POST message, not as part of the url
* There should be a cancel button present that will send the user back to the main page without sending any request to the server

## Given a user has correctly (in terms of input validation) introduced his credentials and clicked the submit/login button
* while the request is being processed, no more interactions will be admitted
    + An indication should be given about the app trying to log in
    + This can be a spinning circle, e.g.
* If the data was correct (username and password matched) the user will be authenticated, see next section
* If the data was not correct, see next section
* If a connection error (timeout, e.g.) happened, a prompt will show a connection timed-out message and offer to retry

## Given a correct sign-in
* The front-end logic will receive an updated cookie
* The front-end logic will load the user's messages (default should point to the received messages)

## Given an incorrect sign-in (password or user doesn't match)
* There was an error logging in, try again (or something like that)
* Number of retries before account being blocked
* (optional) if the long delay is implemented, time until the retry is possible
 
# Read Messages

## As a non-authenticated user I should not be able to read any messages
* (optional) if public messages are implemented this user should be able to read messages sent to public

## As an authenticated user I should be able to read messages addressed to myself
* When in the received tab, the messages addressed to the user will be retrieved from the database using a GET request to the server
* (optional) There should be a limit of messages per page, implementing arrows and page numbers, e.g. << 1 **2** 3 >>
* (optional) There should be a selector to choose between showing 10, 25 or 50 messages per page

## As an authenticated user I should be able to read messages I sent to other users 
* When in the sent tab, the messages sent from user will be retrieved from the database using a GET request to the server
* (optional) There should be a limit of messages per page, implementing arrows and page numbers, e.g. << 1 **2** 3 >>
* (optional) There should be a selector to choose between showing 10, 25 or 50 messages per page

## As an authenticated user I should not be able to read sent or received messages from other users 

## Received messages from the Server will be sanitized to discard any possible XSS attack
* Encoding the message fields should be a good way to do this, refer to [prevent XSS](https://www.ibm.com/developerworks/library/se-prevent/)

## (Optional) As an authenticated user I should be able to filter received and sent messages
* Filter by date
* Filter by recipient (for sent messages)
* Filter by sender (for received messages)
* All filter values should be sanitized to avoid SQL injection and XSS attacks

# Send Messages

## As a non-authenticated user, I should not be able to send messages
* The front-end logic will not show the writing dialog

## As an authenticated user, I should be able to write a new message
* It should be accessible through a write new message button or through a reply button on a given message
* A prompt to the new message dialog should appear when clicking on the button
    + The logic should automatically populate the from field and make it not editable
    + If the new message is prompted by clicking on the reply message, the logic should automatically populate the recipient field and the subject, as RE: (original subject)
* Input sanitization should be applied to the message before sending it to the server to avoid script injection
* A send button should be present
    + When clicked, the contents of the message will be sent to the server using a POST request
