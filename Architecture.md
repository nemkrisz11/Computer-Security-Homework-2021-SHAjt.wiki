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
- There must exist an administrator user, with the following capabilities:
  - Delete uploaded CAFF files
  - Can delete and modify user data (account password)
- After logging in, users must be able to upload CAFF files
- After logging in, users must be able to download CAFF files
- After logging in, users must be able to search between CAFF files using:
  - CAFF file creation date
  - CAFF file creator name
  - CAFF file upload date
  - CAFF file uploader name
  - CAFF file name, given on upload
- After logging in, users must be able to write comments to uploaded CAFF files
- After logging in, users must be able to modify their own password
- The server must store the uploaded CAFF files (and the related user information)
- The server must be able to parse the uploaded CAFF files
- The server must be able to provide a preview of CAFF files for the client
- The server and the client must be able to communicate using the HTTP(S) protocol



### 2.2. Functional requirements