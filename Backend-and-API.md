# Backend architecture and technologies

![](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/System-arch.png)

All components of the server backend were implemented as containerized applications. The multi-container application is managed through docker-compose. 

The backend is made up of the following components.

### Flask container

The flask container publishes port 5000, and provides all the different API functions on this port. It includes a Gunicorn WSGI HTTP server. 
API function calls are routed to the different endpoints defined by the flask application, and the applications responds with different HTTP messages.

### MongoDB container

We use a MongoDB database for storing all our user and CAFF data. The database (called "CaffDatabase") is made available by this container on port 27017.

### Redis container

We use a Redis in-memory database for storing invalidated JWTs. When a user logs out, the JWT corresponding to their current session is blacklisted by the flask application, which uses this Redis database for storing it until it expires.

### Nginx container

The Nginx container makes the flask API functions available from the outside. It publishes port 8080, and routes the requests and responses between the client outside the container network and the backend components. This container is also responsible for enforcing HTTPS by rerouting all insecure HTTP traffic to the HTTPS endpoints. Currently, for demo purposes, we use a self-signed certificate for HTTPS.

# API description
The API endpoints can be viewed in the following [swagger descriptor](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/API/server_descriptor.yml) using the online swagger editor.


The API uses the following object schemas in requests and responses.
| Schema | Properties | 
| --- | --- |
| Error | errorId - string<br/>errorMessage - string  |
| UserCredentials | username - string<br/>password- string  |
| LoginResult | token - string<br/>expire - integer |
| ModifyPassword | username - string<br/>password- string  |
| UserData | username - string<br/>isAdmin - boolean<br/>regDate - integer |
| UserList | users - array of UserData<br/>totalPages - integer |
| CaffList | caffs - array of Caff<br/>totalPages - integer |
| Caff | id - string<br/>numOfCiffs - integer<br/>creationDate - integer<br/>creator - string<br/>uploadDate - integer<br/>uploaderName - string<br/>caffName - string<br/>caffAnimationImage - CaffAnimationImage |
| CaffAnimationImage | duration - integer<br/>width - integer<br/>height - integer<br/>caption - string<br/>tags - array of string<br/>pixelValues - array of integers |
| CaffRaw | name - string<br/>application/caff - string in binary format  |
| CommentToCreate | caffId - string<br/>comment - string  |
| CommentList | comments - array of Comment<br/>totalPages - integer |
| Comment| id - string<br/>caffId - string<br/>username - string<br/>comment - string<br/>date - integer |


The API endpoints are listed in the table below.
| Path | Request method | Parameters | Responses | Description |
| --- | --- | --- | --- | --- |
| /user | get | page and perpage as optional integer query parameters | 200 - Requested user data according to UserList schema<br/>400 - Invalid request | Get users |
| /user/{username} | get | username as mandatory string path parameter | 200 - Requested user data as UserData<br/>400 - Invalid request<br/>404 - User not found | Get user data |
| /user/{username} | delete | username as mandatory string path parameter | 200 - Successful user removal<br/>400 - Invalid request<br/>404 - User not found | Delete user |
| /user/register | post | mandatory UserCredentials in request body | 200 - Successful registration<br/>400 - Failed registration | Register a new user |
| /user/login | post | mandatory UserCredentials in request body | 200 - Successful login<br/>400 - Failed login | Log in a user |
| /user/logout | post | - | 200 - Successful logout<br/>400 - Failed logout | Log out a user |
| /user/password | post | mandatory ModifyPassword in request body | 200 - Successful password modification<br/>400 - Failed password modification | Modify password |
| /caff/{id} | get | Caff id as mandatory string path parameter | 200 - Requested caff according to Caff schema<br/>400 - Invalid request<br/>404 -  Caff not found | Get caff data |
| /caff/{id} | delete | Caff id as mandatory string path parameter | 200 - Successful caff removal<br/>400 - Invalid request<br/>404 - Caffnot found | Delete caff |
| /caff/search | get | searchTerm, username, uploaderName, creationDate, uploadDate, page and perpage as optional string and integer query parameters | 200 - Found caffs as CaffList<br/>400 - Invalid request | Get caffs by search criteria |
| /caff/upload | post | mandatory CaffRaw schema in request body | 201 - Successful caff upload<br/>400 - Failed registration | File to upload |
| /caff/download/{id} | get | Caff id as mandatory string path parameter | 200 - Requested caff data as CaffRaw<br/>400 - Invalid request<br/>404 - Caff not found | Download caff |
| /comment| get | Caff id as mandatory string query parameter and page, perpage as optional integer query parameters | 200 - Comments connected to caff according to CommentList schema<br/>400 - Invalid request | Get users |
| /comment| post | mandatory CommentToCreate in request body  | 201 - Successful comment creation<br/>400 - Invalid request | Post comment |
| /comment | delete | Caff id as mandatory string and commentId as mandatory integer query parameters | 200 - Successful comment removal<br/>400 - Invalid request<br/>404 - Caffnot found | Delete caff |

# Implementation details
Functional requirements are fulfilled via the below detailed components the following ways.

| Functional requirement | Responsible component | Description |
| --- | --- | --- |
| Register an account | RegisterApi | Based on the username and password given in the body of the POST request the component creates a new user |
| Login user | LoginApi |  Based on the username and password given in the body of the POST request the component verifies the user |
| Delete uploaded CAFF files as administrator | CaffDataApi | If the user is administrator the component removes the file from the database based on the id in the DELETE request|
| Delete comments | CommentApi | If the user is administrator the component removes the comment based on the comment and caff id in the DELETE request |
| Delete users | UserDataApi | If the user is administrator the component removes the user based on the username in the DELETE request |
| Modify a user's account password | PasswordChangeApi | Based on the username and password given in the body of the POST request the component updates the password for the user. If the current user is an administrator. If one of the users modifies his own password then no username required in the request, if it is given then the request is rejected if the user is not an administrator  |
| Browse CAFF files | CaffSearchApi | Any logged in user can search for stored CAFF files filtered by the parameters, listed in the table above, given in the query |
| Upload CAFF files | CaffUploadApi | Users can upload CAFF files via POST request. The file from the request will be extracted and parsed in order to save |
| Download CAFF files | CaffDownloadApi | Users can download CAFF files via GET request containing the files id |
| Write comments | CommentApi | Users can post comments to CAFF files. The component extracts the id of the file and the text of the comment from the request's body |
| Store the uploaded CAFF files | CaffUploadApi | The CAFF files are stored in the container on a separated volume |
| Parse the uploaded CAFF files | CaffParser | The CAFF parser module provides functionality to process and parse the CAFF files from byte arrays into an interpretable form |
| Preview of CAFF file | Caff Data handler | The CAFF parser are applied on the byte format files and the necessary features are extracted |
| Communicate using the HTTP(S) | Nginx | The webserver uses the HTTP(S) protocol |

Security requirements are fulfilled the following ways.

| Security requirement | Responsible component | Description |
| --- | --- | --- |
| Never store passwords in plaintext | User model | The User model provides functionality to hash passwords using the argon2 library, which is applied during the registration and password change process |
| Password hashes must never be displayed | User data handler | The API of the data handler does not provide any interface which could be used to query the passwords |
| Limited system strain per user | API | Every API is responsible for defining limit decorators that limit the number of requests served per IP in a given time window |
| Users can only interact with the application after logging in | LoginApi | User must have a valid JWT token for every request |
| Users can register using a unique username and a chosen password | RegisterApi | User must register with a username and a password. The username uniqueness constraint and a password strength constraint is enforced by the API |
| Not possible to register an administrator account using the application interface | RegisterApi | Providing isAdmin attribute via the application interface is not possible because of the implementation of the RegisterApi |
| Administrator only actions | API | Every API that provides administrator restricted actions checks the isAdmin attribute for the current user in each case |
| The server must log all user interactions, errors, and database changes | Log handler | The log hanlders are defined globally and are used by every API locally at every action |
| The app must communicate with the client over a secure protocol | Reverse proxy | The Nginx proxy enforces the use of HTTPS.
