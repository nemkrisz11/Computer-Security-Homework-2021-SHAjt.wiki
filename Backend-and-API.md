# Backend architecture and technologies

<TODO: Include the arch diagram after merging the backend branch>

<TODO: Talk about docker>

<TODO: Talk about the technologies used, and the reasons behind our choices>

# API description
The API for responses and requests use the following schemas in the body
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
| /comment | delete | Caff id as mandatory and commentId as optional string query parameters | 200 - Successful comment removal<br/>400 - Invalid request<br/>404 - Caffnot found | Delete caff |

# Implementation details

<TODO: List functional requirements and show how we fulfilled them>

<TODO: List security requirements and show where and how we fulfilled them>