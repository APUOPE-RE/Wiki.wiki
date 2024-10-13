Student can log in to the APUOPE-RE teaching assistant via the _Log in_ -page. If user has forgotten their password, it can be renewed via _Forgot your password_ -page. Under this FR, there is described what properties _Log in_ -page has and how user can log in to the application.

# 1. Log in
## Description
To use the application, user must first log in to the application. To log in, user must give **username** and **password** in the log in page. Username and password are defined by user, when one has signed up to the application. More about Sign in -page here (link here). If user has forgotten one's password, user can click "Forgot password" to return it. More about returning password here (link here). If the credentials don't match, info/warning text "Invalid credentials. Please try again." is shown on UI. If user has created an account but hasn't verified it, the warning text will be shown. 

## UI & Functionality
The UI of _Log in_ -page is defined below:
- Username and password fields
- Log in button
  - After pressing the _Log in_ -button, system validates given username and password. Validation is done by comparing if there can be found user with given username and password from the database. If credentials are found, user is redirected to the application chat.
- "Forgot your password" link
  - Redirects user to the _Return password_ -page.
- Register -button
  - Redirects user to the _Register_ -page.



![log_in](https://github.com/user-attachments/assets/3761fe5b-59f5-4828-965d-afce6e0c50fb)

# 2. Database
## user-table
User's credentials are stored in database table _users_.
| Column | Type | Key | Nullable | Other |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| id | SERIAL | PRIMARY KEY | FALSE  | - |
| uuid | UUID | - | FALSE | UNIQUE |
| username | VARCHAR(50) | - | FALSE | UNIQUE |
| email | VARCHAR(100) | - | FALSE | UNIQUE |
| password_hash | VARCHAR(255) | - | FALSE | - |
| created | TIMESTAMP | - | FALSE | DEFAULT CURRENT_TIMESTAMP | 
| updated | TIMESTAMP | - | FALSE | - DEFAULT CURRENT_TIMESTAMP<br>- ON UPDATE CURRENT_TIMESTAMP |
| verified | BOOLEAN | - | FALSE | - |

## session-table (confirm is this used)
When user logs in to the application, each session's log in and log out timestamps are stored in database table _session_.
| Column | Type | Key | Nullable |
| ------------- | ------------- | ------------- | ------------- |
| id | INT | PRIMARY KEY | FALSE |
| account_id | INT | FOREIGN KEY users(id) | FALSE |
| log_in  | TIMESTAMP | - | FALSE |
| log_out  | TIMESTAMP | - | TRUE |

## token-table
When a user resets their password, a token is included in the reset password link sent to user's email. Token will have an expiration time and foreign key link to _user_-table.
| Column | Type | Key | Nullable | Other |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| id | INT | PRIMARY KEY | FALSE | - |
| account_id | INT | FOREIGN KEY users(id) | FALSE | - |
| uuid  | UUID | - | FALSE | UNIQUE |
| expiration_time  | TIMESTAMP | - | FALSE | - |