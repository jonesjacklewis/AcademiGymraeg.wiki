```mermaid
---
title: Starting a Test
---
sequenceDiagram
    HomePage->>TestController: Click "Take a test"
    TestController->>TestRepository: Insert a Test (passing currentUser)
    TestRepository->>Database: INSERT INTO Test
    Database->>TestRepository: Return new TestID
    TestRepository->>TestConfigurer: Pass in new Test
    TestConfigurer->>NounRepository: List all Nouns
    NounRepository->>Database: SELECT * FROM Noun
    Database->>NounRepository: Return all nouns
    NounRepository->>TestConfigurer: Return all nouns in a List
    TestConfigurer->>TestConfigurer: Select random Nouns from List, populate new List with selected Nouns
    TestConfigurer->>QuestionConfigurer: Pass in new Test and List of random Nouns
    QuestionConfigurer->>QuestionConfigurer: Get first Noun in List of Nouns
    QuestionConfigurer->>QuestionConfigurer: Select a QuestionType Enum value
    QuestionConfigurer->>QuestionRepository: Insert a Question (passing Test, Noun and QuestionType)
    QuestionRepository->>Database: INSERT INTO Question
    QuestionConfigurer->>QuestionConfigurer: Repeat last 4 steps for all Nouns in List    
    TestConfigurer->>QuestionRepository: Retrieve first unanswered question
    QuestionRepository->>Database: SELECT FIRST FROM QUESTION where TestID=Test.getID AND ActualAnswer=NULL
    Database->>QuestionRepository: Return Question
    QuestionRepository->>TestConfigurer: Return Question
    TestConfigurer->>TestController: Return Question and Test
    TestController->>TestPage: Display question

```

===========================================================================================


```mermaid
---
title: Completing a Test
---
sequenceDiagram
    Model->>TestController: Click "Submit test", pass QuestionIDs and TestID
    TestController->>TestService: UpdateQuestion (passing answer and QuestionID)    
    TestService->>QuestionRepository: Update question (passing in question ID)
    QuestionRepository->>Database: UPDATE Question SET Answer=answer WHERE QuestionID=QuestionID
    TestController->>TestController: Repeat "UpdateQuestion" for all 20 questions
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
    TestService->>TestRepository: Get all tests for this user (passing userID)
    TestRepository->>Database: SELECT * FROM TEST where UserID=UserID
    Database->>TestRepository: Return all matching records
    TestRepository->>TestService: Return all Test objects
    TestService->>QuestionRepository: GetAllQuestionsForTest(passing testID for first test object)
    QuestionRepository->>Database: SELECT * FROM QUESTION where TestID=testID
    Database->>QuestionRepository: Return all matching records
    QuestionRepository->>TestService: Return all Question objects
    TestService->>TestController: Return first Test object and all Question Objects
    TestController->>Model: Update with test, and all questions for test
    TestController->>TestController: Repeat process for all tests associated with the user
    TestController->>Model: Display all tests and questions
```