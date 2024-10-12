Via _Log in_ and _Register_ pages student can start using the teaching assistant. If user has forgotten password, it can be renewed via _Return password_ -page. Under this FR, there is described what properties each of the pages have and how user can log in and register to the application and how user can renew password.

# 1. Log in
## Description
To use the application, user must first log in to the application. To log in, user must give **username** and **password** in the log in page. Username and password are defined by user, when one has signed up to the application. More about Sign in -page here (link here). If user has forgotten one's password, user can click "Forgot password" to return it. More about returning password here (link here). If the credentials don't match, info/warning text "Invalid credentials. Please try again." is shown on UI. If user has created an account but hasn't verified it, the warning text will be shown. 

## UI & Functionality
The UI of log in page is defined below:
- Username and password fields
- Log in button
  - After pressing the _Log in_ -button, system validates given username and password. Validation is done by comparing if there can be found user with given username and password from the database. If credentials are found, user is redirected to the application chat.
- "Forgot your password" link
  - Redirects user to the _Return password_ -page.
- Register -button
  - Redirects user to the _Register_ -page.



![log_in](https://github.com/user-attachments/assets/3761fe5b-59f5-4828-965d-afce6e0c50fb)


# 2. Registration
## Description
Via the registration page, user can create credentials to access the application. To sign up, user must define username and password which to use when logging in. Email is needed for registration so user can confirm the account and renew password, if password was forgotten. If there is already made an account by the given username or email, application shows *e.g.* "There is already a user with this username. Enter different username." or "An account with this email already exists." info/warning text on the UI.

After user has given all needed information and pressed _Register_ -button, system sends a verification email to the email address user has given. APUOPE-RE system uses _mail.apuope@gmail.com_ email address to send verification email. In the verification email, there is a link with unique UUID string at the end of the url. UUID is created for user in registration and saved to database under the credentials that user has given. When user clicks the link, account will be verified and user may log in.

![mail](https://github.com/user-attachments/assets/f092b9a4-435b-423c-a89f-c9c27bd9b29d)


## UI & Functionality
The UI of sign up page is defined below:
- Email, username and password field are placed in the middle of the page under each other.
  - Password must be inserted twice. (?)
- Register -button
  - After user has pressed the _Register_ -button an account, system sends a message to the given email address for user to confirm the account and redirects user back to the log in view. After the account is confirmed, user can log in to the application.
- Log in button
  - Redirects user to the _Log in_ -page.


![sign_up](https://github.com/user-attachments/assets/d82dee13-713d-4761-a136-8b1b01b2a976)


# 3. Return password
## Description
TBD

# 4. Database
User's credentials are stored in database table **Users**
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

# 5. Session
When user logs in to the application, each session's log in and log out timestamps are stored in database table **Session**
| Column | Type | Key | Nullable | Other |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| id | INT | PRIMARY KEY | FALSE | - |
| account_id | INT | FOREIGN KEY Account(id) | FALSE | - |
| log_in  | TIMESTAMP | - | FALSE | - |
| log_out  | TIMESTAMP | - | TRUE | - |