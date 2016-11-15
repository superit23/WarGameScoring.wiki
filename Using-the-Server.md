## Server URI
The servlet URI starts at '/'.

# APIs
All APIs take in parameters as HTTP headers. APIs requiring authentication will take the session as a cookie.
I.E.

    Cookie: JSESSIONID=JSESSION_VARIABLE_FROM_LOGIN

## Login API
The login API manages the authentication and deauthentication of a session.

### /login
Requires Auth: No  
Parameters: username, password  
Returns: Session  

### /logout
Requires Auth: Yes  
Parameters: none  
Returns: nothing  