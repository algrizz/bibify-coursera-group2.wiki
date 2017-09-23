This page will try to capture the overall flow in terms of user interaction with the application and where the possible vulnerabilities can arise so they can be addressed by the design of the underlying functionality.

# Sign-in/Sign-up

## Requirements 

* As a new user, I would like to register in the system so I can start sending messages
    + The register button/link should be easily visible from the landing page
    + Registration procedure should be as simple as possible without compromising security
* As an existing user, I would like to sign into the system using my existing credentials
    + Two-step verification is not a must, but if implemented, it should be as fast as possible
* As a logged in user, the links to register/sign-in should no longer be visible
    + They can be replaced by the link to the user's profile, e.g.

## Possible vulnerabilities

* Attacker tries to breach a user's password
    + Passwords should be checked to avoid weak passwords
        - The length of the password should be between 8 and 20 characters
        - It should contain special characters
        - (We could) Give user advice as to create the password by using two common words separated by an hyphen "-" or underscore "_"
        - (We could) Maintain a list of common passwords to check against and not accept passwords in that list
    + A retry delay should be introduced to stop brute force attacks
        - A delay of ~ 1 second between the first three login attempts should be implemented
        - (We could) Add an additional delay of ~ 20 seconds for the 3rd to 5th attempt
        - (We could) Block the account after the 3rd or 5th login attempt, requiring a password reset to reactivate

* Attacker tries to register using an existing username to overwrite the password
    + A check should be performed to avoid this from happening

* Attacker tries to perform a DDoS attack by trying to register/sign-in all usernames in a very short amount of time
    + Every connection from a browser should be assigned a sessionID token
        - The same delay should be implemented as for sign-ins but  based on this session token
        - (We could) add additional delays based on the IP address 

## Mock-ups / Lines of thought

# Messaging

## Requirements