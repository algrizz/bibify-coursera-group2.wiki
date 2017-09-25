This page will try to capture the overall flow in terms of user interaction with the application and where the possible vulnerabilities can arise so they can be addressed by the design of the underlying functionality.

# Sign-in/Sign-up

## Requirements 

* As a new user, I would like to register in the system so I can start sending messages
    + The register button/link should be easily visible from the landing page
    + Registration procedure should be as simple as possible without compromising security
* As an existing user, I would like to sign into the system using my existing credentials
    + Two-step verification is not a must, but if implemented, it should be as fast as possible
* As an existing user, I need to be able to recover my password if I forget it
* As a logged in user, the links to register/sign-in should no longer be visible
    + They can be replaced by the link to the user's profile, e.g.

## Possible vulnerabilities

* Attacker tries to breach a user's password
    + Passwords should be checked to avoid weak passwords
        - The length of the password should be between 8 and 20 characters
        - It should contain special characters
        - (optional) Give user advice as to create the password by using two common words separated by an hyphen "-" or underscore "_"
        - (optional) Maintain a list of common passwords to check against and not accept passwords in that list
    + A retry delay should be introduced to stop brute force attacks
        - A delay of ~ 1 second between the first three login attempts should be implemented
        - (optional) Add an additional delay of ~ 20 seconds for the 3rd to 5th attempt
        - (optional) Block the account after the 3rd or 5th login attempt, requiring a password reset to reactivate

* An attacker tries to reset the user's password to gain access to his account
    + The password reset should be confirmed by following the link in the mail (or other mechanism)
    + (optional) if we have a two-factor authentication, request a code to confirm the password reset comes from a valid source

* Attacker tries to register using an existing username to overwrite the password
    + A check should be performed to avoid this from happening

* Attacker tries to perform a DDoS attack by trying to register/sign-in all usernames in a very short amount of time
    + Every connection from a browser should be assigned a sessionID token
        - The same delay should be implemented as for sign-ins but  based on this session token
        - (optional) add additional delays based on the IP address 

## Mock-ups / Lines of thought

# Messaging

## Requirements

* As a not signed-in user, I should not be able to see any messages
    + (optional) Implement public messages (something like open-letters) so they appear even for not logged-in users
        - (optional) to avoid bloating the main board, this public messages should be limited to N per day per user

* As a not signed-in user, I should not be able send messages (neither public nor private)
    + (optional) Allow not signed-in users to read public messages

* As a signed-in user, I should be able to see messages addressed to (or sent by) me
    + (optional) Implement a nav-bar to filter messages as public, sent, received

* As a signed-in user, I should be able to send a message to other user
    + (optional) Add a configuration parameter to the user's profile where he can select if he wants to accept messages from everyone or just from people in their agendas (this would mean implementing and storing agendas, which might be too much for the time we have)

## Possible vulnerabilities

* An attacker, not logged-in tries to read/send messages
    + A check should be performed to only allow signed-in users to request read/send messages 
        - (optional) Add a parameter in the cookie to give attackers something to lose time on trying to modify the logged-in status in the cookie just to see it makes no difference because it is not used by the server :)

* An attacker, logged-in, tries to read messages from other user
    + The check to retrieve the messages should check username against session ID and confirm the match so this can't happen

* An attacker, logged-in, tries to send a message as other user
    + Same as above

* (Optional) If we implement agendas, an attacker, not in the user's agenda, tries to send a message to the user, which doesn't accept messages from other users not in his agenda.
    + An additional check should be performed to first validate the ID of the sender and then check it is in the recipient agenda  

## Mock-ups / Lines of thought

# Others

## Requirements
* We should provide a Privacy Policy and Terms and Conditions both during registration and easily accessible at the website (e. g. in the footer)

## (Optional) Additional Features

* As a user, I would like to see the messages sent from the same contact grouped as a conversation
* As a user, I'd like to be notified when a message is sent to me





