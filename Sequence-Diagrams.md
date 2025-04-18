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
    TestPage->>TestController: Click "Submit test", pass QuestionIDs and TestID
    TestController->>QuestionRepository: Update question (passing in first question ID)
    QuestionRepository->>Database: UPDATE Question SET Answer=answer WHERE QuestionID=QuestionID
    TestController->>TestController: Repeat "UpdateQuestion" for all 20 questions
    TestController->>QuestionRepository: Get all questions for this test
    QuestionRepository->>Database: SELECT * FROM QUESTION where TestID=TestID
    Database->>QuestionRepository: Return all matching records
    QuestionRepository->>TestController: Return all matching question objects in a List
    TestController->>Question: Call GetScore
    Question->>TestController: Return CorrectAnswer==ActualAnswer (pass/fail)
    TestController->>TestController: Repeat until scores retrieved for all questions in the List
    TestController->>ResultsPage: Display total score
```

===========================================================================================

```mermaid
---
title: Abandoned tests
---
sequenceDiagram
    TestPage->>TestController: Test cancelled, or browser closed, or connection lost (passing in testID)
    TestController->>QuestionRepository: Delete all questions for this test (passing testID)
    QuestionRepository->>Database: DELETE * FROM QUESTION where TestID=TestID
    TestController->>QuestionRepository: Delete this test (passing testID)
    QuestionRepository->>Database: DELETE * FROM Test where TestID=TestID
```

===========================================================================================

```mermaid
---
title: Viewing a test
---
sequenceDiagram
    HomePage->>TestController: View all previous tests (optional: passing userID)
    TestController->>TestRepository: Get all tests (optional: passing userID)
    TestRepository->>Database: SELECT * FROM TEST (optional: where UserID=UserID)
    Database->>TestRepository: Return all matching records
    TestRepository->>TestController: Return all Test objects in a List
    TestController->>QuestionRepository: GetAllQuestionsForTest(passing testID for first test object)
    QuestionRepository->>Database: SELECT * FROM QUESTION where TestID=testID
    Database->>QuestionRepository: Return all matching records
    QuestionRepository->>TestController: Return all Question objects in a List
    TestController->>Question: Call GetScore
    Question->>TestController: Return CorrectAnswer==ActualAnswer (pass/fail)
    TestController->>TestController: Repeat until scores retrieved for all questions in the List
    TestController->>TestController: Calculate total score
    TestController->>ResultsPage: Update with test, and results
    TestController->>TestController: Repeat process for all tests in the List
    TestController->>ResultsPage: Display all tests and questions
```