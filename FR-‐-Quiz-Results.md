This page explains how the implemented tool should make the results of previous quizzes available for viewing to track how well users have learned the course objectives.

# 1. Description
The implemented tool should store, fetch, and display quiz results. It also analyzes the overall results and provides feedback. In addition, it should allow users to export both the list of quiz results and the overall analysis as a file (PDF)..

# 2. UI & Functionality
- Displaying quiz results
  - The quiz page shows a list of quizzes they have completed in the left sidebar.
  - The saved list is displayed in reverse chronological order as a group by a relative date (“today,” “last week,” and “last month”).
  - Clicking on a quiz result in the list opens the results for the specified quiz.
  - When a quiz result is opened, it is highlighted in the quiz results list.
  - The quiz results display the following items for each question:
    - question sentence
    - topic area
    - user's answer
    - correct/model answer
    - user's score
    - completed date and time

- Displaying results analysis
  
TBD

- Exporting results
  - Both the results page and the results analysis page have a button or similar function that allows users to export the results to a file format.
  - The results can be downloaded on users' devices as a PDF file.

# 3. Database
**TBD**
## quiz-table
User's quiz results are stored in the database table _quizzes_.
| Column | Type | Key | Nullable | Other |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| quiz_id | SERIAL | PRIMARY KEY | FALSE  | - |
| question_sentence | TEXT | - | FALSE | - |
| topic_area | VARCHAR(255) | - | FALSE  | - |
| correct_answer | TEXT | - | FALSE | - |

## quiz_result-table
User's quiz results are stored in the database table _quiz_results_.
| Column | Type | Key | Nullable | Other |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| result_id | SERIAL | PRIMARY KEY | FALSE  | - |
| username | VARCHAR(50) | - | FALSE | UNIQUE<br>- References to a _users_ table |
| quiz_id | SERIAL | - | FALSE | UNIQUE<br>- References to a _quizzes_ table |
| user_answer | TEXT | - | FALSE | - |
| score | INTEGER | - | FALSE | - |
| created | TIMESTAMP | - | FALSE | DEFAULT CURRENT_TIMESTAMP |