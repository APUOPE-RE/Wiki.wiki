By registering to APUOPE-RE application, student can start using the APUOPE-RE teaching assistant tool. Registering is done via _Register_ -page and account verification is done through the link sent to the email address defined by the user. Under this page, there is specified what properties are included in the _Register_ -page and how the registration flow goes.

# 1. Registration
## Description
Via the registration page, user can create credentials to access the application. To sign up, user must define username and password which to use when logging in. Email is needed for registration so user can confirm the account and renew password, if password was forgotten. If there is already made an account by the given username or email, application shows *e.g.* "There is already a user with this username. Enter different username." or "An account with this email already exists." info/warning text on the UI.

After user has given all needed information and pressed _Register_ -button, system sends a verification email to the email address user has given. APUOPE-RE system uses _mail.apuope@gmail.com_ email address to send verification email. In the verification email, there is a link with unique UUID string at the end of the url. UUID is created for user in registration and saved to database under the credentials that user has given. When user clicks the link, account will be verified and user may log in.

![mail](https://github.com/user-attachments/assets/f092b9a4-435b-423c-a89f-c9c27bd9b29d)


## UI & Functionality
The UI of _Sign up_ -page is defined below:
- Email, username and password field are placed in the middle of the page under each other.
  - Password must be inserted twice.
- Register -button
  - After user has pressed the _Register_ -button an account, system sends a message to the given email address for user to confirm the account and redirects user back to the log in view. After the account is confirmed, user can log in to the application.
- Log in button
  - Redirects user to the _Log in_ -page.


![sign_up](https://github.com/user-attachments/assets/d82dee13-713d-4761-a136-8b1b01b2a976)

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
