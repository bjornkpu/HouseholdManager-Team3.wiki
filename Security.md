# System Security
## SQL-Injection
To prevent SQL-injection, we have implemented prepared statements in our DAO classes which prevents the user from injecting malicious SQL-queries to the database.
## Cross-Site Scripting (XSS)
To prevent XSS we escape all the user inputs before it is sent to the database.These checks are usually done client-side in JavaScript, but some of the logic is also handled in the Service classes.  
 We used the [OWASP XSS Cheat Sheet](https://www.owasp.org/index.php/XSS_Filter_Evasion_Cheat_Sheet) to test injecting malicious code to the application.
## Password Encryption
To maintain expected password security, the passwords are hashed with sha256 client-side, then salted and rehashed on the server before stored in the database. 
## Sessions
To log in to the system, you will need a username and password. When logged in, the user is given a session. If a session does not exist the user will be logged out and redirected to login page from the system. The session also has a expiry date.  
## Handling HTTP requests
To prevent GET,POST,PUT and DELETE requests from unauthorized users, you will need a valid session which is checked server-side upon each HTTP request.
