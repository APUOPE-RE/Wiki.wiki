On this page, there is a description of how the implemented tool should store and fetch conversation history to improve their learning.

# 1. Description
The implemented tool should store and fetch conversation history. 

# 2. UI & Functionality
- Starting a Conversation:
  - Users can start a new conversation by clicking the “+” button. If nothing is entered after clicking “+”, the record will not be created.

- Saving Timing:
  - When a user starts a new conversation session (input), the content of that session is saved as part of the conversation history.
  - Users can add a new input to past conversations, and the content of that input is saved additionally.

- Session Identification:
  - The system automatically classifies the date and time of the session based on when it was last updated. 

- Display Order:
  - The saved conversation history is displayed in reverse chronological order based on when it was last updated, with the most recent session appearing at the top. 
  - Each conversation history is displayed as a group by a relative date (e.g. “today”, “last week”, “last month”). 

- Detailed View of History:
  - Users can select a session from the history list to view its entire conversation content.

- History Retention Period:
  - If there is a setting for the retention period of conversation history, sessions that have surpassed this period will be automatically deleted.

![photo_2024-09-28_15-00-15](https://github.com/user-attachments/assets/6bca0c51-d9e3-4d13-adf4-ed25577cf50a)

# 3. Database
**TBD**
## conversation-table
User's conversation sessions are stored in the database table _conversations_.
| Column | Type | Key | Nullable | Other |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| conversation_id | SERIAL | PRIMARY KEY | FALSE  | - |
| username | VARCHAR(50) | - | FALSE | UNIQUE<br>- References to a _users_ table |
| created | TIMESTAMP | - | FALSE | DEFAULT CURRENT_TIMESTAMP |
| updated | TIMESTAMP | - | FALSE | DEFAULT CURRENT_TIMESTAMP<br>ON UPDATE CURRENT_TIMESTAMP |

## message-table
<br>User's messages are stored in the database table _messages_.
| Column | Type | Key | Nullable | Other |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| message_id | SERIAL | PRIMARY KEY | FALSE  | - |
| conversation_id | SERIAL | - | FALSE  | - References to a _conversations_ table |
| username | VARCHAR(50) | - | FALSE | UNIQUE<br>- References to a _users_ table |
| message_text | TEXT | - | FALSE | - |
| created | TIMESTAMP | - | FALSE | DEFAULT CURRENT_TIMESTAMP |
