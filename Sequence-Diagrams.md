```mermaid
---
title: Starting a Test
---
sequenceDiagram
    Student->>TestController: Click "Take a test", store UserID
    TestController->>TestService: Start Test
    TestService->>TestRepository: Insert a Test (passing UserID)
    TestRepository->>Database: INSERT INTO Test
    Database->>TestRepository: Return new TestID
    TestRepository->>TestService: Return new TestID, store TestID
    TestService->>NounRepository: Select random noun
    NounRepository->>Database: SELECT * FROM Noun WHERE NounID="randomnumber"
    Database->>NounRepository: Return Noun record
    NounRepository->>TestService: Return Noun object
    TestService->>TestService: Select random QuestionType Enum value
    TestService->>TestService: Calculate correct answer
    TestService->>QuestionRepository: Insert a Question (passing TestID, Noun.getID, QuestionType, CorrectAnswer)
    QuestionRepository->>Database: INSERT INTO Question    
    TestService->>TestService: Repeat until 20 Question objects created
    TestService->>QuestionRepository: Retrieve first unanswered question
    QuestionRepository->>Database: SELECT FIRST FROM QUESTION where ActualAnswer=NULL
    Database->>QuestionRepository: Return question
    QuestionRepository->>TestService: Return question
    TestService->>TestController: Return question and testID
    TestController->>Student: Display question

```

```mermaid
---
title: Updating a Test
---
sequenceDiagram
    Student->>TestController: Submit an answer, store QuestionID
    TestController->>TestService: UpdateQuestion (passing answer and QuestionID)    
    TestService->>QuestionRepository: Update question (passing in question ID)
    QuestionRepository->>Database: UPDATE Question SET Answer=answer WHERE QuestionID=QuestionID
    TestService->>QuestionRepository: Retrieve next unanswered question
    QuestionRepository->>Database: SELECT FIRST FROM QUESTION where ActualAnswer=NULL
    Database->>QuestionRepository: Return question
    QuestionRepository->>TestService: Return question
    TestService->>TestController: Return question and testID
    TestController->>Student: Display question
```