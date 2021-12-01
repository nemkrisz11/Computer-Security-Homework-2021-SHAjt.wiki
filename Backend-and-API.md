# Backend architecture and technologies

# API description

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