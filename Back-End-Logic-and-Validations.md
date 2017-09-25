The server logic should implement a REST API that can be used by the client to authenticate users and receive/send messages

# HTTPS traffic
To avoid several possible attacks, the server will not allow any operation on the HTTP protocol except for http://domain.com/index.html, which will redirect to https://domain.com/index.html

Any other traffic on the HTTP protocol will be filtered

# Database Dump
As per the project description, it will be necessary to provide a complete database dump in the address https://domain.com/dbdump
* It can be done encrypted

# index.html
The index.html should provide links to the login and register pages. These pages can be actual pages or just be endpoints for the server to validate the data sent

# Login/Registration
## login and register
https://domain.com/login and https://domain.com/register should only accept POST requests

The body of these requests will be the login/register form

## verify-account
https://domain.com/verify-account will be used to accept the GET requests used to verify an account. The reason to use GET is we will need to send an email with a link and it will have to include the one-time verification code in the URL.
* After a valid verification, the user should be redirected to login.html (if exists) or index.html so he can log in the system

# Mail box
To simplify the FrontEnd it could be better to redirect a signed-in user to some https://domain.com/mailbox.html page that is only served if the user is correctly authenticated. This way index.html doesn't need to maintain lots of scripts.
* This mailbox.html has to implement a logout button so the user can close the session (add requirement to UI and frontend)

## get-messages
The front end should be able to access a user's messages by using a GET request to https://domain.com/get-messages. 
* The user's credentials should be checked before getting the messages
* Some parameters can be included in the URL
    + type=sent/received/(optional)public
    + (optional) start=number (for getting previous messages)
    + (optional) n_messages=number (number of messages to obtain)
    + (optional) filter=string (in the form of from:user, to:user, search string, e.g.)

## send-message
The client should be able to send a new message by using a POST request to https://domain.com/send-message
* The user's credentials should be checked before storing the message
* The body of the POST request should contain
    + sender: this will be checked against the received credentials to make sure it matches
    + recipient: this will be checked to find out if the username exists at all
        - (optional) a get-users endpoint could be created to allow the front-end to avoid sending messages to nonexistent users
        - (optional) if the privacy checks are implemented a check will be needed to assure the recipient allows receiving a message from this sender
    + subject: string, limited to N characters (~ 80)
    + body: string, limited to N characters (~ 5000)
    + (optional) pseudo_random_id: an small number just to check the message hasn't been sent twice, checked against the subject. Should be renewed for every new message

The time of the message will not be sent, as it will be added by the server just before storing it into the DB

# Cookie/Session Management 
Some additional reading needed to see what's needed to prevent cookie replay attacks

* The used cookie should contain the following information:
    + SessionID: a pseudo-random 256 bits token. It shouldn't contain any information about the user
    + Secure: forces to only share the cookie over HTTPS connections
    + HttpOnly: prevents the client side from accessing the cookie via scripts in the DOM
    + SameSite: prevents sending the cookie to other sites, giving some marginal protection against cross-site request forgery attacks
    + Path: restricts sending the cookie to the defined paths only in the server
    + Expiry/Renewal/Max-Age: to manage the lifespan of the cookie. If we want the sophisticated approach, we should try the renewal so the cookie session ID is updated often. Otherwise, setting the expiry to ~10-15 minutes should be OK
(good read on [session management](https://www.owasp.org/index.php/Session_Management_Cheat_Sheet))

* When a new connection is established, if no cookie exists it will be created by the server
    + The cookie should be created for the user anonymous (which has to be blacklisted from the possible users during registration)
    + The sessionID token and the user it belongs to should be stored in the non relational database. 
        - (optional) They can be protected by salting to avoid leaking session IDs, but if they are short-lived this is not that important 
    + Alongside the sessionID, the database should contain information about the user such as browser or IP
        - IP can be bad if the users are accessing the system through their mobile phones
        - The attacker can use the same browser as the victim

* When a user access the the app with an invalid cookie
    + A cookie is invalid when
        - The user signs out
        - The cookie has expired
        - The cookie sent doesn't match the browser/IP parameters stored in the database
    + A prompt should be given telling him the session has expired
    + If the cookie existed it should be revoked
    + He should be redirected to main and given a new anonymous cookie, which will be equivalent to the new connection described above

* When a user access the app with a valid cookie
    + It should be redirected to mailbox.html (unless he was asking for /dbdump)
