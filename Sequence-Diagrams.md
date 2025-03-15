```mermaid
---
title: Starting a Test
---
sequenceDiagram
    Model->>TestController: Click "Take a test", store UserID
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
    TestController->>Model: Display question

```

===========================================================================================


```mermaid
---
title: Updating a Test
---
sequenceDiagram
    Model->>TestController: Submit an answer, store QuestionID
    TestController->>TestService: UpdateQuestion (passing answer and QuestionID)    
    TestService->>QuestionRepository: Update question (passing in question ID)
    QuestionRepository->>Database: UPDATE Question SET Answer=answer WHERE QuestionID=QuestionID
    TestService->>QuestionRepository: Retrieve next unanswered question
    QuestionRepository->>Database: SELECT FIRST FROM QUESTION where ActualAnswer=NULL
    Database->>QuestionRepository: Return question
    QuestionRepository->>TestService: Return question
    TestService->>TestController: Return question and testID
    TestController->>Model: Display question
```

===========================================================================================


```mermaid
---
title: Completing a Test
---
sequenceDiagram
    Model->>TestController: Submit test or Submit last answer, store QuestionID and TestID
    TestController->>TestService: UpdateQuestion (passing answer and QuestionID)    
    TestService->>QuestionRepository: Update question (passing in question ID)
    QuestionRepository->>Database: UPDATE Question SET Answer=answer WHERE QuestionID=QuestionID
    TestController->>TestService: GetScore (Passing in TestID)
    TestService->>QuestionRepository: Get all questions for this test
    QuestionRepository->>Database: SELECT * FROM QUESTION where TestID=TestID
    Database->>QuestionRepository: Return all matching records
    QuestionRepository->>TestService: Return all matching question objects
    TestService->>Question: Call GetScore
    Question->>TestService: Return CorrectAnswer==ActualAnswer (pass/fail)
    TestService->>TestService: Repeat until scores retrieved for all questions
    TestService->>TestController: Return total score
    TestController->>Model: Display total score
```

===========================================================================================

```mermaid
---
title: Abandoned tests
---
sequenceDiagram
    Model->>TestController: Test cancelled, or browser closed, or connection lost (passing in testID)
    TestController->>TestService: DeleteTest (passing testID)  
    TestService->>QuestionRepository: Delete all questions for this test (passing testID)
    QuestionRepository->>Database: DELETE * FROM QUESTION where TestID=TestID
    TestService->>QuestionRepository: Delete this test (passing testID)
    QuestionRepository->>Database: DELETE * FROM Test where TestID=TestID
```

===========================================================================================

```mermaid
---
title: Viewing a test
---
sequenceDiagram
    Model->>TestController: View all previous tests (passing userID)
    TestController->>TestService: GetAllTestsForUser (passing userID)  
    TestService->>TestRepository: Get all questions for this user (passing userID)
    TestRepository->>Database: SELECT * FROM TEST where UserID=UserID
    Database->>TestRepository: Return all matching records
    TestRepository->>TestService: Return all Test objects
    TestService->>QuestionRepository: GetAllQuestionsForTest(passing testID for first test object)
    QuestionRepository->>Database: SELECT * FROM QUESTION where TestID=testID
    Database->>QuestionRepository: Return all matching records
    QuestionRepository->>TestService: Return all Question objects
    TestService->>TestController: Return first Test objects and all Question Objects
    TestController->>Model: Update with test, and all questions for test
    TestController->>TestController: Repeat process for all tests associated with the user
    TestController->>Model: Display all tests and questions
```