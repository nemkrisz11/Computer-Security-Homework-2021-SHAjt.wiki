## 1. Introduction

Technology stack (beautify pls):
- Client:
  - Android app written in Kotlin
- Server:
  - C/C++ CAFF parser
  - Python (Flask) backend
  - MongoDB database

## 2. Requirements

### 2.1. Functional requirements

- Users must be able to register an account, using a username and a password
- Users must be able to login using their registered username and password
- There must exist an administrator user, with the following additional capabilities:
  - Delete uploaded CAFF files
  - Delete comments on uploaded CAFF files
  - Can delete and modify user account password (this includes other administrators)
- There may be more than one administrator user
- After logging in, users must be able to browse CAFF files
- After logging in, users must be able to search between CAFF files using:
  - CAFF file creation date
  - CAFF file creator name
  - CAFF file upload date
  - CAFF file uploader name
  - CAFF file name, given on upload
- After logging in, users must be able to upload CAFF files
- After logging in, users must be able to download CAFF files
- After logging in, users must be able to write comments to uploaded CAFF files
- After logging in, users must be able to modify their own password
- The server must store the uploaded CAFF files (and the related user information)
- The server must be able to parse the uploaded CAFF files
- The server must be able to provide a preview of CAFF files for the client
- The server and the client must be able to communicate using the HTTP(S) protocol

![](https://raw.githubusercontent.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/main/Documentation/Use-case.png)

### 2.2. Security requirements

#### 2.2.1. Confidentiality

- The server must not store user passwords in plaintext, only as salted hashes.
- The password hashes must never be displayed to the users (including administrators).
- Only administrators can see the list of registered users.
- The client and the server must communicate over a secure protocol (HTTPS).

#### 2.2.2. Integrity

- Users can only modify their own passwords.
- Administrators can modify the password of any user.
- Only administrators can delete uploaded CAFF files.
- Only administrators can delete comments on uploaded CAFF files.

#### 2.2.3. Availability

#### 2.2.4. Authentication

- Users can only interact with the application after logging in.
- Users can register using a unique username and a chosen password (min length 8).
- It is not possible to register an administrator account using the application interface.

#### 2.2.5. Authorization

- Without logging in, the application only shows the login screen.
- Only administrators can:
  - Modify another user's password
  - Delete a user
  - Delete uploaded CAFF files
  - Delete comments on uploaded CAFF files

#### 2.2.6. Auditing

- The server logs all user interactions

### 2.3. Assets and data flow

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Data-flow.png)

### 2.4. Threat and vulnerability analysis

#### 2.4.1. Spoofing

- Non-administrator attempts to perform an action that requires administrator privileges:
  - Attempts to delete a user
  - Attempts to modify another user's password
  - Attempts to delete an uploaded CAFF file
  - Attempts to delete a comment
- Non-registered actor attempts to use user-level features (upload CAFF, comment, etc.)
- User attempts to post comment / upload CAFF in a way that the displayed user information will be incorrect.

#### 2.4.2. Tampering

- User or non-registered actor attempts to modify the database in an unsupported way (e.g. modify CAFF data)
- User attempts to execute a command on the server (OS command, database query, etc.) using an input source:
  - Username / password on register or login screen
  - Username / creator / creation timestamp on CAFF browser view
  - CAFF file contents

#### 2.4.3. Repudiation

- Actor attempts to perform an action in a way that it will not be logged by the server.
- Actor attempts to modify logs on the server.
- User attempts to post comment / upload CAFF in a way that the logged user information will be incorrect.

#### 2.4.4. Information disclosure

- 

#### 2.4.5. Denial of Service

- Actor attempts to overload the webserver by sending too many requests.
- User attempts to upload an oversized CAFF file to block other uploads or put strain on the server.

#### 2.4.6. Elevation of Privilege

- User attempts to gain administrator privileges by hijacking an administrator's session cookie.
- User attempts to become an administrator by modifying the user database (using an injection vulnerability).

### 2.5. Security mechanisms

- TODO

### 2.6. Component diagram of the server backend

### 2.7. Sequence diagrams (<- give this a better name)

Note: Use the same components as on the component diagram!!!

#### 2.7.1. Login

#### 2.7.2. Register

#### 2.7.3. Upload CAFF

#### 2.7.4. Download CAFF

#### 2.7.5. Search CAFF

#### 2.7.6. Comment on uploaded CAFF

#### 2.7.7. Modify password (own and another user's)

#### 2.7.8. Delete user

#### 2.7.9. Delete uploaded CAFF files

#### 2.7.10. Delete comments on uploaded CAFF files