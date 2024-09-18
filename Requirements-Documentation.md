# 1. Introduction
This project aims to develop a Large Language Model (LLM) powered online teaching assistant for the Requirements Engineering (RE) course. Leveraging LLMs, this web application will provide students with dynamic, context-sensitive support throughout the course, including real-life examples, explanations, quizzes, and additional learning resources.

## 1.1 Background
The responsible teacher for the RE course at Tampere University wanted to implement a system that utilized LLM as a teaching assistant. 
This project will be developed by Group 5 of the Systems Engineering Project course. The main objective of this project is to develop a system that will help students understand the RE concepts and reduce the workload of the responsible teacher.
In this system, students can get explanations of course content, take quizzes, and get answers to their questions. Tests and questions should be personalized as history is accumulated.
The project's success will be based on the feasibility of the functional implementation, ease of use, and accuracy of information in the content provided. This application is planned for future implementation in actual requirements engineering courses.

## 1.2 Main Objectives
- **Provide Contextual Support**: Analyze lecture and textbook content to generate tailored examples and explanations, relating theoretical concepts to practical applications.
- **Create Quizzes**: Generate quizzes that assess students' understanding of key concepts, with adaptive difficulty based on previous quiz performance.
- **Offer Additional Learning Support**: Provide other forms of assistance, such as answering questions related to course content, offering supplementary materials and inform where student may find more information about discussed matter (e.g. lesson or subject).


# 2. Requirements Gathering
## 2.1 Stakeholders
### 2.1.1 Responsible teacher
- **Role**: Decision-maker, User
- **Participation**: Requirement interview, Sprint meeting, User Testing

### 2.1.2 Students
- **Role**: User
- **Participation**: User Testing

### 2.1.3 University IT support?
- To be determined (if needed)

## 2.2 Existing System Analysis
### Pg4n: A similar project from a past course ### 
- **Cloud service**: Amazon Web Service (AWS)
- **LLM**: Llama 2 70B by Meta
- **Programming language**: Python (can't remember libraries)
- **Editor**: VSCode (except the lambda-function in AWS)
- **Others**: Docker (to simulate Linux-environment), Poetry, Github


# 3. Preliminary Requirements
## 3.1 Functional Requirements
### 3.1.1 Interactive Assistance
- **Example Generation**: APUOPE-RE should generate real-world and tailored examples relevant to course material based on lecture notes and textbooks.
- **Explanation of Concepts**: Provide detailed explanations of complex concepts to improve student comprehension.

### 3.1.2 Quizzing System
- **Dynamic Quizzes**: Create quizzes that evaluate the students' grasp of lecture material.
- **Adaptive Learning**: Adjust quiz difficulty based on student performance, offering more challenging questions or additional support.

### 3.1.3 Learning Support
- **Question Answering**: The assistant should answer student questions related to course content.
- **Conversation Memory**: The assistant should track and remember previous conversations to provide context-sensitive answers, ensuring better interaction continuity and relevance.
- **Additional Resources**: Provide supplementary resources or guidance for further study if required.
- **Summary Generation**: The assistant should provide summaries or key points of lessons, text book chapters and materials.

## 3.2 Non-functional Requirements
### 3.2.1 Accuracy and Bias Mitigation
- **Relevance and Precision**: Ensure that all content, including examples and quizzes, is accurate, relevant to the course material, and free from bias.

### 3.2.2 Technology Stack
- **Web Application**: The assistant will be a web-based application, allowing easy access and integration with the university’s infrastructure.
- **Frontend**: Next.js
- **Backend**: Java
- **Interfaces**: REST
- **LLM**: LLaMA
- **Database** : To be ditermined

### 3.2.3 Privacy and Security
- **Conversation history**: Ensure the security of each student's personal conversations with the assistant.
- **GDPR**: The system must comply with the regulations of the GDPR law when processing personal data.

## 3.3 System Requirements
- **Software Requirements**: The application should be developed using technologies familiar to the team to minimize risks and reduce learning curves.
- **Hardware Requirements**: The system should be deployable on standard cloud infrastructure.
- **Performance Requirements**: To be determined (Maybe need to know the expected number of students)
- **Scalability Requirements**: The system should be scalable to accommodate future growth in user numbers or additional features.
- **Cross-Platform Usability**: The system should work on different platforms like browsers and devices.
- **Conversation history**: Ensure the security of each student's personal conversations with the assistant.
- **GDPR**: The system must comply with the regulations of the GDPR law when processing personal data.