The database will need to store users, passwords, sessions and messages

# Users
We need to be able to store personal information about the user, possibly storing
    + username
    + email
    + first name(s)
    + last name(s)
    + gender
    + birthday

# Passwords
We can decide if we want to store passwords in the same table as users or on a separate one. Anyway, passwords shouldn't be stored in plain text. At the very least, we should hash them using salt, so we would store id; salt; hash(pwd + salt).
    + We could use SHA-256 or SHA-512 to hash the password
    + (Optional) We could add pepper to the hashing so we do e.g. hash(pepper + pwd + salt)

# Session IDs

## Generating and storing the session IDs
A no-SQL database could be used to store active sessions. These sessions will be used to check the user the session corresponds to. Some characteristics for this storage could be:

* A session ID is generated randomly (128-bit random code should be OK) and sent back to the user in a cookie 
* If no user is stored for the session, the system should assume an anonymous user and thus a non-authenticated user
    + This still allows to filter requests and delaying them based on the session ID
* When the user authenticates, the session ID entry is updated to contain username, expiry time and possibly other parameters such as IP address or web browser.
    + storing these extra parameters can help prevent attacks from stolen cookies being reused 
    + (optional) this extra information can be hashed together to form only pairs of hash-session ID. This would make more difficult to use stored sessions if for any reason the database were compromised.

## Using self-contained session IDs
I we decide not to store the session IDs, they can be generated using SHA-256/512 over the username, salt or secret key and other parameters so the user is totally identified by this instead of having to store the session ID and the user in the database.

## Pros and Cons of using stored/non-stored session IDs
Storing the session ID looks like the overall preferred way as it is more secure.
The only pros of not storing the session ID is one less database/table and a faster computation, that shouldn't be very significant anyway.

# Messages

## Database for the messages
Filtering, sorting and finding messages sent to/from a user looks more like something a relational database like SQL(ite) is more suited to than a non-relational one, so the messages should be part of an SQL database table.

Every message should have a structure like id;from;to;time;subject;body

## Messages/Database Encryption
Messages should be encrypted before storing them in the database or we could encrypt the whole database. The later seems more usable, as there are already some libraries to do so. We could use [SQL Cipher](http://charlesleifer.com/blog/encrypted-sqlite-databases-with-python-and-sqlcipher/) or another similar library.

The problem with this, would be to store the keys. To do so, we can make use of Ubuntu keyring, but we might find some trouble implementing it. A fallback solution will be to store a hashed key in a file only readable from a super user.
