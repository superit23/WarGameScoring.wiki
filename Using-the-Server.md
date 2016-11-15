## Server URI
The servlet URI starts at '/'.

# APIs
All APIs take in parameters as HTTP headers. APIs requiring authentication will take the session as a cookie.
I.E.

    Cookie: JSESSIONID=JSESSION_VARIABLE_FROM_LOGIN

---
## Login API
The login API manages the authentication and deauthentication of a session.

### POST /login
Requires Auth: No  
Authorization: All  
Parameters: username, password  
Returns: Session  
Function: Authenticates a user  

### POST /logout
Requires Auth: Yes  
Authorization: Authenticated Users  
Parameters: none  
Returns: nothing  
Function: Deauthenticates a user  

---
## User API
The user API allows for the creation, retrieval, updating, and deletion of users.

### POST /user
Requires Auth: Yes  
Authorization: admin  
Parameters: username, password, role, team, score  
Returns: User  
Function: Creates a user  

### GET /user
Requires Auth: Yes  
Authorization: admin, same user  
Parameters: username  
Returns: User  
Function: Retrieves a user

### PUT /user
Requires Auth: Yes  
Authorization: admin, same user  
Parameters: username, password, role, team, score  
Returns: nothing  
Function: Updates a user  

### DELETE /user
Requires Auth: Yes  
Authorization: admin  
Parameters: username  
Returns: nothing  
Function: Deletes a user  

---
## Coin API
The coin API allows for the creation, retrieval, deletion, and depositing of coins.

### POST /coin
Requires Auth: Yes  
Authorization: admin  
Parameters: username  
Returns: Coin  
Function: Creates a coin

### GET /coin
Requires Auth: Yes  
Authorization: Authenticated Users  
Parameters: none  
Returns: ArrayList of Coin  
Function: Retrieves all coins for the calling user  


### DELETE /coin
Requires Auth: Yes  
Authorization: admin  
Parameters: uuid  
Returns: nothing  
Function: Deletes a coin  

### POST /deposit
Requires Auth: No  
Authorization: All  
Parameters: uuid, username  
Returns: nothing  
Function: Deposits a coin for the user  