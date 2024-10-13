Through the _Forgot your password_ -page user can send a request to reset their password. With a link sent to user's email, user can reset their password in a 30 minute time cap. After successful password reset, user may instantly log in to the APUOPE-RE teaching assistant tool with the new password.

# 1. Forgot your password
## Description
On _Log in_ -page, there is a link via which user can change password, if they have forgotten it. For user to reset the password, they must give the email address under which the account has been created. To that email address, APUOPE-RE system sends a reset password link from email address _mail.apuope@gmail.com_. Clicking the link, user can define new password for the account.

## UI & Functionality
The UI of _Forgot your password?_ -page is defined below:
- Email field placed in the center of the UI
  - In the email field user must enter the email address that was used to create the account and for which they want to reset the password
- Reset password -button (? confirm text)
  - After clicking the button, system verifies that there is an existing account created for the given email address.
    - If account exists, system sends an email to the given email address. Email includes a link via which account's password can be changed. After button is sent, UI will show an info message "The password reset link has been sent to the email address <email address here>."
    - If no account was found for the given email address, there will be shown an info/warning text "No account found for given email."
on UI.

<UI pic here>

# 2. Reset password
## Description
After the user has navigated to the _Reset password_ -page via the link sent to given email address, user can define new password. At the end of the reset password link, there is an expiring token string. The token has been saved in the _reset_password_ -table **or** _token_ -table. An expiration time of 30 minutes from its creation is set for each token. More about token usage in APUOPE-RE project under page <link token how to page here>.

## UI & Functionality
The UI of _Reset password_ -page is defined below:
- In the middle of the UI, there is two input fields for the new password. With two fields, there can be assured that user inserts the new password correctly and that user can remember the new password. The fields have following labels:
  - New password
  - Confirm password<br>
- Change password -button
  - When clicking the button, new password is saved to database for the user. The correct user, which password is changed, is verified by the unique UUID string at the end of the page URL.

<UI pic here>

# 3. Database
## token-table
When a user resets their password, a token is included in the reset password link sent to user's email. Token will have an expiration time and foreign key link to _user_-table.
| Column | Type | Key | Nullable | Other |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| id | INT | PRIMARY KEY | FALSE | - |
| account_id | INT | FOREIGN KEY users(id) | FALSE | - |
| uuid  | UUID | - | FALSE | UNIQUE |
| expiration_time  | TIMESTAMP | - | FALSE | - |