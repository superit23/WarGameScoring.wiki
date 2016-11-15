## Server URI
The servlet URI starts at '/'.

# APIs
All APIs take in parameters as HTTP headers. APIs requiring authentication will take the session as a cookie.
I.E.

    Cookie: JSESSIONID=JSESSION_VARIABLE_FROM_LOGIN

## Login API
The login API manages the authentication and deauthentication of a session.

### POST /login
Requires Auth: No  
Authorization: All  
Parameters: username, password  
Returns: Session  

### POST /logout
Requires Auth: Yes  
Authorization: Authenticated Users  
Parameters: none  
Returns: nothing  

## User API
The user API allows for the creation, retrieval, updating, and deletion of users.

### POST /user
Requires Auth: Yes  
Authorization: admin  
Parameters: username, password, role, team, score  
Returns: User  

### GET /user
Requires Auth: Yes  
Authorization: admin, same user  
Parameters: username  
Returns: User  

### PUT /user
Requires Auth: Yes  
Authorization: admin, same user  
Parameters: username, password, role, team, score  
Returns: nothing  

### DELETE /user
Requires Auth: Yes  
Authorization: admin  
Parameters: username  
Returns: nothing  