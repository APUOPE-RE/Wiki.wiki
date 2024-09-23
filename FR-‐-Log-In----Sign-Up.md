Via log in and sign up page student can start using the teaching assistant. In this page, there is described what properties and how user can log in or sign up to the application.

# 1. Log in
## Description
To use the application, user must first log in to the application. To log in, user must give **username** and **password** in the log in page. Username and password are defined by user, when one has signed up to the application. More about Sign in -page here (link here). If user has forgotten one's password, user can click "Forgot password" to return it. More about returning password here (link here).

## UI
The UI of log in page is defined below:
- On top of the page there is the application logo
- Username and password field are placed in the middle of the page under each other
- Log in button, which takes user to the application chat, if username can be found from the database and password matches username's password
- "Forgot your password" link, which takes to the Return password -page
- Sign up -button, which takes to the Sing up -page  

<figma pics here>

# 2. Sign up
## Description
Via the sign up page, user can create credentials to access the application. To sign up, user must define username and password which to use when logging in. (some other we ask??) If there is already made an account by the given username, application shows *e.g.* "There is already a user with this username. Enter different username." info/warning text on the UI.

## UI
The UI of sign up page is defined below:
- Username and password field are placed in the middle of the page under each other
- Sign up -button, which creates an account for user
- Log in button, which takes the user to the log in page

<figma pics here>

# 3. Return password
## Description
TBD

# 4. Database
User's credentials are stored in database table **Account**
| Column | Type | Key | Nullable |
| ------------- | ------------- | ------------- | ------------- |
| id | INT |  PRIMARY KEY | FALSE |
| username | VARCHAR(50) | - | FALSE |
| password  | VARCHAR(50) | - | FALSE |

# 5. Session
When user logs in to the application, each session's log in and log out timestamps are stored in database table **Session**
| Column | Type | Key | Nullable |
| ------------- | ------------- | ------------- | ------------- |
| id | INT | PRIMARY KEY | FALSE |
| account_id | INT | FOREIGN KEY Account(id) | FALSE |
| log_in  | TIMESTAMP | - | FALSE |
| log_out  | TIMESTAMP | - | FALSE |