## November
| Date  | Name of tester | Test scope  | Test title/name | Pass or Failed  | Link to bug issue (if valid) | Bug solved(yes/no) if valid| Link to test file  |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1.11.2024  | Atte Tanskanen |  Access Management |  New user registration and Login | Fail  | https://github.com/APUOPE-RE/frontend/issues/41  | Yes  |  - |   |
| 1.11.2024  | Atte Tanskanen |  UI |  Spelling issue in Toolbar | Fail  | https://github.com/APUOPE-RE/frontend/issues/42  | Yes  |  - |   |
| 6.11.2024  | Atte Tanskanen  |  Access Management | Password reset  |  Fail | https://github.com/APUOPE-RE/backend/issues/34  | No  | [System testing - Run 6.11.2024.xlsx](https://github.com/user-attachments/files/17651181/System.testing.-.Run.6.11.2024.xlsx)  |   |
| 8.11.2024  | Atte Tanskanen |  UI |  UI responsiveness/Usability on mobile | Fail  | [Issue #54](https://github.com/APUOPE-RE/frontend/issues/54) and [Issue #55](https://github.com/APUOPE-RE/frontend/issues/55)  | Yes  |  - |   |
| 15.11.2024  | Atte Tanskanen |  UI |  Spelling issue in Toolbar | Fail  | https://github.com/APUOPE-RE/frontend/issues/42  | Yes  |  - |   |
| 15.11.2024  | Atte Tanskanen |  Access Management |  New user registration, Login and Password reset| Pass  | - | - |  [System testing - Run 15.11.2024.xlsx](https://github.com/user-attachments/files/17781003/System.testing.-.Run.15.11.2024.xlsx) |
| 18.11.2024  | Atte Tanskanen |  Access Management |  New user registration, Login and Password reset| Pass  | - | - | [System testing - Run 18.11.2024.xlsx](https://github.com/user-attachments/files/17805034/System.testing.-.Run.18.11.2024.xlsx) |
| 20.11.2024  | Atte Tanskanen  | UI  |  Branch #84, new navbar button design  | Pass  |  https://github.com/APUOPE-RE/frontend/pull/84 | Yes  |  - | -  |
| 23.11.2024  |  Atte Tanskanen | Access Management / Chatting with LLM |  Login / Starting a new chat |  Pass / Fail | Issue for creating previous conversations: https://github.com/APUOPE-RE/frontend/issues/38  |  Yes (creation of chat list was delayed) |  [System testing - Run 23.11.2024.xlsx](https://github.com/user-attachments/files/17881930/System.testing.-.Run.23.11.2024.xlsx) |
| 30.11.2024  |  Atte Tanskanen | Access Management / Chatting with LLM | Register/Login/Password reset/Chatting  |  Pass |  - | -  |  [System testing - Run 30.11.2024.xlsx](https://github.com/user-attachments/files/17966260/System.testing.-.Run.30.11.2024.xlsx) |


## December
| Date  | Name of tester | Test scope  | Test title/name | Pass or Failed  | Link to bug issue (if valid) | Bug solved(yes/no) if valid| Link to test file  |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1.12.2024  |  Atte Tanskanen | Access Management / Chatting with LLM | Branch #91/Register/Login/Password reset/Chatting  |  Pass |  - | -  |  [System testing - Run 1.12.2024.xlsx](https://github.com/user-attachments/files/17970124/System.testing.-.Run.1.12.2024.xlsx) |
| 1.12.2024  | Fumika Matsuda | Access management | Reset Password/ Login | Fail  | https://github.com/APUOPE-RE/backend/issues/58 | No  | -  |
|  2.12.2024 |  Atte Tanskanen |  Access Management |  Login | Fail  | https://github.com/APUOPE-RE/backend/issues/54  |  Yes  | [Exploratory testing - Login - 2.12.2024.docx](https://github.com/user-attachments/files/17983499/Exploratory.testing.-.Login.-.2.12.2024.docx)  |
| 3.12.2024  | Atte Tanskanen  | Access Management / Chatting with LLM  | Login/Logout/Chatting with LLM  | Pass  |  - | -  |  Automated test cases |
| 4.12.2024  | Atte Tanskanen | Access management / Chatting with LLM / Quiz  | Registering / Login / Chatting with LLM / Quiz generating and result exporting  | Pass  | -  | -  |  [System testing - Run 4.12.2024.xlsx](https://github.com/user-attachments/files/18013830/System.testing.-.Run.4.12.2024.xlsx) |
| 8.12.2024  | Fumika Matsuda | Access management | Chatbot/ Quiz Maker / Previous Quizzes | Fail  | https://github.com/APUOPE-RE/backend/issues/57 | No  | -  |
|   |   |   |   |   |   |   |   |
|   |   |   |   |   |   |   |   |
|   |   |   |   |   |   |   |   |
|   |   |   |   |   |   |   |   |
|   |   |   |   |   |   |   |   |

## Automation of the System Testing process
3 automated test files were made in python, utilizing Robot Framework and its Seleniumlibrary:

### chatTest.robot
chatTest.robot is a script that tests logging in to the application with correct credentials, choosing a topic and prompting the chatbot with text. If the test runs as intended, the app let's the user login, directs them to the chatbot page, where the user chooses a topic and prompts the LLM, gets a response, and then logs the user out, taking them back to the login page.

```
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${Login-Url}    http://localhost:3000/login     # URL to the login page of the tool
${Browser}      Chrome                       # Name of the browser the tests are run on
${Chatbot-Url}  http://localhost:3000/chatbot   # URL to the Chatbot page of the tool
${prompt}   Tell me about requirements engineering in software development      # Prompt to insert into the Chatbot

*** Test Cases ***
LoginTest
    Open Browser To Login Page
    Type In Username    testUser@gmail.com   # User email
    Type In Password    password    # User password
    Submit Credentials
    Chatbot Page Should Be Open
    Press New Conversation
    Type In Prompt
    Submit Prompt
    Press Logout
    Login Page Should Be Open
    [Teardown]    Close Browser

*** Keywords ***
Open Browser To Login Page
    Open Browser    ${Login-Url}     ${Browser}
    wait for condition    return document.readyState == "complete"

Type In Username
    [Arguments]    ${username}
    input text    id=email  ${username}

Type In Password
    [Arguments]    ${password}
    input text    id=passwordHash  ${password}

Submit Credentials
    click button    id=submit-login

Chatbot Page Should Be Open
    wait until location does not contain    ${Login-Url}
    wait for condition    return document.readyState == "complete"

Press New Conversation
    click image    id=new_conversation
    click element    id=Lecture 2
    click button    id=create_chat

Type In Prompt
    input text    id=input  ${prompt}

Submit Prompt
    click button     id=submit_prompt
    wait until page contains element    bot_response

Press Logout
    click image    id=user-icon
    click button    id=logout-button

Login Page Should Be Open
    wait until location does not contain    ${Chatbot-Url}
    wait for condition    return document.readyState == "complete"
```

### loginTest.robot
loginTest.robot is a script that tests logging in to and out of the application with correct credentials. If the test runs as intended, the app let's the user login, directs them to the chatbot page, and then logs them out, taking them back to the login page.

```
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${Login-Url}    http://localhost:3000/login     # URL to the login page of the tool
${Browser}      Chrome                        # Name of the browser the tests are run on
${Chatbot-Url}  http://localhost:3000/chatbot   # URL to the Chatbot page of the tool

*** Test Cases ***
LoginTest
    Open Browser To Login Page
    Type In Username    testUser@gmail.com   # User email
    Type In Password    password    # User password
    Submit Credentials
    Chatbot Page Should Be Open
    Press Logout
    Login Page Should Be Open
    [Teardown]    Close Browser

*** Keywords ***
Open Browser To Login Page
    Open Browser    ${Login-Url}     ${Browser}
    wait for condition    return document.readyState == "complete"

Type In Username
    [Arguments]    ${username}
    input text    id=email  ${username}

Type In Password
    [Arguments]    ${password}
    input text    id=passwordHash  ${password}

Submit Credentials
    click button    id=submit-login

Chatbot Page Should Be Open
    wait until location does not contain    ${Login-Url}
    wait for condition    return document.readyState == "complete"

Press Logout
    click image    id=user-icon
    click button    id=logout-button

Login Page Should Be Open
    wait until location does not contain    ${Chatbot-Url}
    wait for condition    return document.readyState == "complete"
```

### badLoginTest.robot
badLoginTest.robot is a script that tests logging in to the application with bad credentials. If the test runs as intended, the app blocks the login.

```
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${Login-Url}    http://localhost:3000/login     # URL to the login page of the tool
${Browser}      Chrome                        # Name of the browser the tests are run on
${Chatbot-Url}  http://localhost:3000/chatbot   # URL to the Chatbot page of the tool

*** Test Cases ***
LoginTest
    Open Browser To Login Page
    Submit Credentials
    Type In Username    wrong@gmail.com     # Incorrect user email
    Type In Password    fake        # Incorrect password
    Submit Credentials
    Login Page Should Be Open
    [Teardown]    Close Browser

*** Keywords ***
Open Browser To Login Page
    Open Browser    ${Login-Url}     ${Browser}
    wait for condition    return document.readyState == "complete"

Type In Username
    [Arguments]    ${username}
    input text    id=email  ${username}

Type In Password
    [Arguments]    ${password}
    input text    id=passwordHash  ${password}

Submit Credentials
    click button    id=submit-login

Login Page Should Be Open
    wait until location does not contain    ${Chatbot-Url}
    wait for condition    return document.readyState == "complete"
```


### How to run the automated test cases:
1. Make sure the following are installed to your computer:
- Python
- Robot framework
- Seleniumlibrary for Robot framework

Installation instruction for Python and Robot framework: https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html

Installation instructions for Seleniumlibrary: https://robotframework.org/SeleniumLibrary/

2. Navigate and run the chosen test case in the command prompt or in the terminal of your choice:
![image](https://github.com/user-attachments/assets/26c090fa-f7ec-451b-a47b-c35cd62dd016)

3. After running a test, a test report is generated, with information on run test steps, and whether or not the test has concluded successfully:
![image](https://github.com/user-attachments/assets/6c99b3f0-3e1f-4307-bc55-2547fea3b6d3)



