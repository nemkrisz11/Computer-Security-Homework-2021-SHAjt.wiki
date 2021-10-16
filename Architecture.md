# 1. Introduction

This open-source project contains the client and server components needed to setup and operate a small "webshop" for sharing user-created animation files through the internet, using the HTTP(S) protocol for remote access. The animation files must all use a custom file format (CAFF - CrySyS Animated File Format). The webshop is based on a client-server architecture, where the client is a mobile application created for the Android operating system. The "webshop" has no payment features implemented, but the architecture would support their future implementation.

The technology stack of the project:
- Client:
  - Android app written in Kotlin
  - Communicates with the server using HTTPS
- Server:
  - C/C++ CAFF parser
  - Python (Flask) backend
  - MongoDB database

# 2. Requirements

We gathered the functional requirements by listing the most basic, expected features of a webshop which fulfills the task specification.
Using our functional requirements, and the CIA-AAA models, we also gathered the security requirements for the system.

## 2.1. Functional requirements

- Users must be able to **register an account**, using a username and a password
- Users must be able to **login** using their registered username and password
- There must exist an administrator user, with the following additional capabilities:
  - **Delete uploaded CAFF files**
  - **Delete comments** on uploaded CAFF files
  - Can **delete users**
  - Can **modify a user's account password** (this does not include other administrators)
- There may be more than one administrator user
- After logging in, users must be able to **browse CAFF files**
- After logging in, users must be able to **search between CAFF files** using:
  - CAFF file creation date
  - CAFF file creator name
  - CAFF file upload date
  - CAFF file uploader name
  - CAFF file name, given on upload
- After logging in, users must be able to **upload CAFF files**
- After logging in, users must be able to **download CAFF files**
- After logging in, users must be able to **write comments** to uploaded CAFF files
- After logging in, users must be able to **modify their own password**
- The server must store the uploaded CAFF files (and the related user information)
- The server must be able to parse the uploaded CAFF files
- The server must be able to provide a preview of CAFF files for the client
- The server and the client must be able to communicate using the HTTP(S) protocol

The functional requirements also highlight the use-cases, which are displayed on the following use-case diagram:

![](https://raw.githubusercontent.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/main/Documentation/Use-case.png)

## 2.2. Security requirements

### 2.2.1. Confidentiality

- The server must not store user passwords in plaintext, only as salted hashes.
- The password hashes must never be displayed to the users or the administrators.
- Users can only see the preview and search parameters (e.g. upload date) of the uploaded CAFF files and the comments on the uploaded CAFF files.
- Only administrators can see the list of registered users.
- The client and the server must communicate over a secure protocol (HTTPS).

### 2.2.2. Integrity

- Users can only modify their own passwords.
- Only administrators can modify the password of any user.
- Only administrators can delete users.
- Only administrators can delete uploaded CAFF files.
- Only administrators can delete comments on uploaded CAFF files.

### 2.2.3. Availability

- The system load what an individual user can cause to the system should be limited.
- Users should not be able to affect the connectivity between the internal components of the system.

### 2.2.4. Authentication

- Users can only interact with the application after logging in.
- Users can register using a unique username and a chosen password (min length 8).
- It is not possible to register an administrator account using the application interface.

### 2.2.5. Authorization

- Without logging in, the application only shows the login screen.
- Only administrators can:
  - Modify another user's password.
  - Delete a user.
  - Delete uploaded CAFF files.
  - Delete comments on uploaded CAFF files.

### 2.2.6. Auditing

- The server must log all user interactions, errors, and database changes.

# 3. Design

In this section we enumerate the different assets present in our architecture, and show their connectivity using a data-flow diagram.
Next, using the STRIDE model, we analyze the possible threats our system may face during its operation, and then we address each threat with corresponding security mechanisms we plan to implement.
In the following subsection, we present the UMLSec-extended component diagram of the designed system.
Finally, we present a dynamic view of our use-cases and abuse-cases in the the form of sequence diagrams.

## 3.1. Assets and data-flow

Based on our requirements, we can immediately identify certain logical assets of the system:
- A user database is required for storing the username and password of each user. This is also needed for identifying which account should have administrator privileges.
- A comment database is required for storing the comments posted by the users. Entries in this database must store an identifier of the CAFF upload, under which the comment is supposed to be displayed. It should also store the username or id of the poster, the comment's text contents, and, ideally, also a timestamp.
- A CAFF database is required for storing the uploaded CAFF files, alongside the header information extracted by the CAFF parser (like the creator name), the upload date, the uploader's username and other metadata.
- A log database is required for storing event logs.

Additionally, all the listed databases should be accessed by a handler component. We already mentioned the CAFF parser too, which is another logical asset of the system. Finally, authentication and access-control should both be logical assets.

The following data-flow diagram outlines the basic components (logical assets) of the system, and the types of messages traveling between them.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Data-flow.png)

Physical assets of the system include the mobile phone, which runs the client application, the server computer. 
Additional physical assets, like the network infrastructure between the client and the server, and human assets are outside the scope of the current design document.

## 3.2. Threat and vulnerability analysis

The following subsections, corresponding to the STRIDE model, contain different threats and abuse-cases, using a variety of attacker models, that have to be considered when planning and implementing the security mechanisms of the future system.

In the following, the role "actor" signifies any of the following 3 roles:
  - Non-registered actor
  - User
  - Administrator (User with additional privileges)
  
### 3.2.1. Spoofing

- Non-administrator attempts to perform an action that requires administrator privileges:
  - Attempts to delete a user
  - Attempts to modify another user's password
  - Attempts to delete an uploaded CAFF file
  - Attempts to delete a comment
- Non-registered actor attempts to use user-level features (upload CAFF, comment, etc.)
- User attempts to post comment / upload CAFF in a way that the displayed user information will be incorrect.

### 3.2.2. Tampering

- Actor attempts to modify the database in an unsupported way (f.e., by using an injection vulnerability).
- Administrator or user attempts to execute a command on the server (OS command, database query, etc.) using an input source:
  - Username / password on register or login screen
  - Username / creator / creation timestamp on CAFF browser view
  - CAFF file contents

### 3.2.3. Repudiation

- Actor attempts to circumvent the conditions for logging a performed action (f.e., by crafting the right HTTP(S) packets).
- Actor attempts to modify the server logs (f.e., by using an injection vulnerability).
- User attempts to post comment / upload CAFF in a way that the logged user information will be incorrect (f.e., by crafting the right HTTP(S) packets).

### 3.2.4. Information disclosure

- Actor attempts to read data directly from the database (f.e., by using an injection vulnerability).
- Actor attempts to intercept the communication between the webserver and a user or administrator.

### 3.2.5. Denial of Service

- Actor attempts to overload the webserver by sending too many requests (f.e, login requests).
- User attempts to upload a malformed / oversized / too many CAFF file(s) to block other uploads or put strain on the server.
- Non-registered actor attempts to block access to a database by inserting data into the database that blocks the data handler from further read actions.

### 3.2.6. Elevation of Privilege

- User attempts to gain administrator privileges by hijacking an administrator's session.
- User attempts to become an administrator by modifying the user database (f.e., by using an injection vulnerability).
- User attempts to achieve arbitrary code execution or shell access on the server by exploiting a memory corruption vulnerability in some component of the system (like the CAFF parser, which is written in C/C++, a no-memory-safe language, and processes files uploaded by the users).

## 3.3. Security mechanisms

In this subsection, we address all threats and abuse-cases described in the previous subsection, and provide some specific technologies or design patterns that should be implemented in in order to fulfill the security requirements that are expected of our system.

Relating to authentication, and confidentiality:
- Authentication is done through a username and a password.
- Passwords provided during registration are hashed and salted using Argon2, then stored in the User database.
- Usernames provided during registration are stored in the User database in plaintext format.
- Client-Server communication is done through the HTTPS protocol, which includes encryption for all data sent through the communication channel. Additionally, the secure flag must be set for all cookies, and the use of other available security features should be considered.

Relating to access-control:
- Administrator specific features are not available for regular users.
- The Access control component supervises administrator specific features.

Relating to logging and auditing:
- The Log Data handler creates an entry inside the Log database any time one of the following events occures:
  - A new user is registered
  - A login attempt is made (successful or failed)
  - A user is deleted
  - A password is modified
  - A CAFF file is downloaded / uploaded / parsed / stored in the database / deleted
  - A comment is posted / deleted
  - An error or exception is thrown in any component of the system

Relating to input handling:
- Input sanitization is performed in the data handler components before any interaction with the database.
- The non-memory-safe components of the system should be thoroughly reviewed and tested using static and dynamic methods.
- A coding conventions should be enforced for all languages used. This is especially important for any non-memory-safe languages used.
- The CAFF file parser rejects CAFF files that are too large or malformed.

Relating to availability and defense against denial-of-service attempts:
- Rate limiting should be implemented for each remote IP address (user connection):
  - Register attempts: 10 / h
  - Login attempts: 30 / m
  - Modify own password: 5 / d
  - CAFF search: 1 / s
  - CAFF downloads, uploads, comments: 10 / m
  - Administrator-only actions: 30 / m

## 3.4. Static view of the server backend components

Based on our use-cases and dataflow diagram, we created a component diagram of the server backend, which can provide a full, static view of the system's components, and their published internal and external interfaces.
The component diagram of the server backend can be seen below.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Component-Diagram.png)

On the left border of the CAFF repository system are the published external interfaces.
These represent the different use-cases of the system, in other words, the different types of HTTP GET or POST requests sent by the client, which our system is willing to handle (has a defined function for).

We marked some of the external interfaces as critical in terms of security.
These interfaces are the ones which can trigger functions that handle or return some form of user data.
For example, the `Request User Data` interface (used when the admin checks the list of users) must never reveal password hashes or sensitive user data to the admin, or anyone (secrecy: password, high: user data). 

The channel between the client and the server must be encrypted (e.g. by using HTTPS), especially since all requests have some form of sensitive data. Login and Register requests send the user password to the server, and all actions which require login will send the active session's cookie to the server. These secrecy requirements are considered trivial, and are not displayed as UMLSec notes on the component diagram.

The internal components of the backend, and their role in the system:
- `Authenticator`: Handles logins and logouts, and verifies if a session is active.
- `Access Control`: Verifies user privileges.
- `Log Data Handler` and `Log Database`: Keeps logs of user interactions and internal events. For the list of logged events, see Section 3.3.
- `User Data Handler` and `User Database`: Stores and manages usernames, passwords, admin flags.
- `Comment Data Handler` and `Comment Database`: Stores and manages comments by id, username, and content.
- `CAFF Data Handler` and `CAFF Database`: Stores and manages CAFF data by different header fields, timing information, and raw image data.

The most critical internal component of the system is the `User Database`, since it stores the password hashes of the users, which must never be revealed to any users or admins, and must never be modified without the correct privileges. The admin flag must never be modified as a result of any external interaction, which is why input sanitization is critical.

All other databases are critical too, since data integrity must be preserved.
The `Authentication` and `Access Control` components are critical, since they fulfill crucial security roles, and must not be bypassable.

## 3.5. Dynamic functionality

In this section we present a dynamic view of the way our use-cases are handled by the server backend.
The sequence diagrams are intended to provide a high-level view of the functionality, and do not show all function calls and checks the final implementation will have.

Subsections 3.5.11. and 3.5.12. provide examples of how some very specific abuse-cases are handled.
The session and privilege checks on the other sequence diagrams also cover many of the abuse-cases we previously listed.

### 3.5.1. Login / Logout

User logins are handled by the authentication component. The login action requires two parameters, a username and a password.
The Authentication Component will request the password hash belonging to username from the User Data Handler.
It will then hash the received password, and compare it to the stored one which came from the database.
On success, the user's session is activated, and the successful login event is logged.
On failure, the login is rejected, and the failed login event is logged.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_Login.png)

We did not prepare separate sequence diagrams for the logout action (on user request or session timeout).
The logout request has two parameters, the username and the session. The authentication component will check if the session is active, and belongs to the user referenced by the username parameter, and will invalidate the session on success.

### 3.5.2. Register

Users can register an account using a username and a password.
The username must be unique.
The user's password is hashed and stored in the User Database, along with the username.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_Register.png)

### 3.5.3. Upload CAFF

Since this action requires login, the Authentication Component must validate the user's session cookie. Unauthenticated requests will be logged.
The uploaded CAFF file is parsed, and the information extracted by the parser and the uploader's username is stored in a structured way inside the CAFF Database.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_CAFF_Upload.png)

### 3.5.4. Download CAFF

Since this action requires login, the Authentication Component must validate the user's session cookie. Unauthenticated requests will be logged.
The requested CAFF will be fetched by the CAFF Data Handler, and the CAFF data will be sent back to the user.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_CAFF_Download.png)

### 3.5.5. Search CAFF

Since this action requires login, the Authentication Component must validate the user's session cookie. Unauthenticated requests will be logged.
The user will pass the search criteria, the CAFF Data Handler will perform the filtering on the stored CAFF files, and the user will receive back the list of relevant caff_ids, for which the client will automatically download the preview and comment data.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_CAFF_Search.png)

### 3.5.6. Comment on uploaded CAFF

Since this action requires login, the Authentication Component must validate the user's session cookie. Unauthenticated requests will be logged.
Comments are sent by the user as string parameters, and the relevant caff_id also has to be passed in the request.
The Commend Data Handler must check if the caff_id actually belongs to a real, previously uploaded CAFF file before the comment data can be stored in the Comment Database.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_Comment.png)

### 3.5.7. Modify password (own and another user's)

Since this action requires login, the Authentication Component must validate the user's session cookie. Unauthenticated requests will be logged.
A user attempting to modify their own password will have to send the new password as a parameter.
The User Data Handler will hash the new password, and will replace the old password hash with the new one in the User Database.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_Modify_UserPassword.png)

Modifying another user's password is a privileged function, and there is an additional privilege check involved in the request, which is handled by the Access Control Component.
If the privilege check succeeds, the modification of the password hash happens the same way as previously detailed.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_Modify_UserPassword_Admin.png)

### 3.5.8. Delete user

Since this action requires login, the Authentication Component must validate the user's session cookie. Unauthenticated requests will be logged.
This is a privileged function, and there is an additional privilege check involved in the request, which is handled by the Access Control Component.

If the required authentication and privilege checks are successful, the User Data Handler will simply delete the entry from the User Database, which belongs to the username sent in the request parameter.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_Delete_User.png)

### 3.5.9. Delete uploaded CAFF files

Since this action requires login, the Authentication Component must validate the user's session cookie. Unauthenticated requests will be logged.
This is a privileged function, and there is an additional privilege check involved in the request, which is handled by the Access Control Component.

If the required authentication and privilege checks are successful, the CAFF Data Handler will simply delete the entry from the CAFF Database, which belongs to the caff_id sent in the request parameter.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_CAFF_Delete.png)

### 3.5.10. Delete comments on uploaded CAFF files

Since this action requires login, the Authentication Component must validate the user's session cookie. Unauthenticated requests will be logged.
This is a privileged function, and there is an additional privilege check involved in the request, which is handled by the Access Control Component.

If the required authentication and privilege checks are successful, the Comment Data Handler will simply delete the entry from the Comment Database, which belongs to the comment_id sent in the request parameter.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_Delete_Comment.png)

### 3.5.11. Specific abuse-case: NoSQL injection on login

The sequence diagram below shows a specific abuse-case: an attempt to perform a NoSQL injection attack on the login page.
We enforce the expected parameter types (in this case, string) on the parameters in the request, which is enough to mitigate NoSQL injection in the case of MongoDB (PyMongo).

The user on this sequence diagram attempts to pass dictionary objects as the username and password parameters, expecting to receive back all entries or the first entry from the User Database (depending on the query function used), since the request is made for entries where the username and password are not equal to 1 (will match everything).

Since the parameters are converted to strings, the username query will run normally, but will not find any matches to the string `'{"$ne":1}'`.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_Abuse_NoSQL_Injection.png)

### 3.5.12. Specific abuse-case: Brute-force login

In this example the user repeatedly sent login requests to the server, attempting some form of brute-force attack or denial-of-service.
We do not plan on implementing account locking for too many failed logins, but the IP-based rate-limiting will help mitigate the previously mentioned attacks.

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Sequence%20diagrams/Sequence_Abuse_DOS.png)

# 4. Testing

In this section we list the different software and techniques we plan to use for testing the functionality and security of our system.
For the purpose of testing, we divide the system into three main components: the CAFF parser, the backend and the frontend, since these three components will be implemented using different programming languages, and serve wildly different functionalities.

## 4.1. Functional testing

The purpose of functional testing is to validate that the software components act in accordance with their pre-defined functional requirements.

For testing the CAFF parser, we will create unit-tests, which will will run the CAFF parser on the example CAFF files.
The unit-tests can be considered successful, if the header fields are correctly collected from the file (according to the CAFF file specification), and the exported raw image data can be displayed by the python imaging library.

We will create unit-tests for all functions of the backend (f.e., adding a comment, deleting a user, etc). 
The tests will use mock objects for the database and the client (with different privileges). 
The unit tests will be ran using PyTest.

The testing of the frontend android application will be done using unit-test, with a mocked backend.
We will test if the packets sent by the application are correct.

## 4.2 Security testing

We use three different languages across all components of the system: Python, C++17, and Kotlin.

We plan to setup a CI pipeline on GitHub, which will run a few different static analysis tools on our code:
- Python -> PEP8 enforced with PyLint ([PyLint security plugin](https://libraries.io/pypi/pylint-secure-coding-standard)), SonarCloud
- C++17 -> SonarCloud (in GitHub CI)
- Kotlin -> SonarCloud (in GitHub CI)

For the dynamic testing of the CAFF parser, we plan to use the AFL fuzzer and Valgrind.
The acceptance criteria for our dynamic tests are:
- No memory leaks
- No true positive issues and vulnerabilities from static analysis tools
- 2 fuzzer tests: run for 4 hours -> fix issues, retest with same inputs -> run again for 2 hours -> if no unique crashes, done