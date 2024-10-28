# 1. Description
After logging in, users can change their current password.

# 2. UI & Functionality

The UI for the Change Password function is defined as follows.

- "Settings" or "Change Password" page:
After logging in, users can navigate to a page named "Settings" or "Change Password." This page has a password change form.

- Password change form
The form has fields for the current password, the new password, a confirmation of the new password, and a “Change Password” button to submit the form for verification.
If any of the following are true, pressing the Change Password button will not complete the change, and an error message will be displayed to the user
1. The current password is incorrect
2. If the new password and the new password confirmation do not match
3. If the new password does not meet the system's password criteria (TBD)

- If all the conditions are met and the password is changed, a success message will be displayed to the user. (The user will be automatically logged out and redirected to the login page...? If so, the clear instruction about it should be anywhere.) In addition, the user's credentials are updated and stored in the database table _users_.

- If the user cannot remember their current password, a route to “Forget Password” will be provided. (The user will be logged out and directed to reset their password from “Forget Password.”)

# 3. Database
## user-table
User's credentials are updated and stored in database table _users_.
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
