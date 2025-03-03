```mermaid
---
title: Database ERD
---
erDiagram
    USER |--||{ TEST : takes
    USER {
        int Id
        string Email
        string HashedPassword
        string FirstName
        string Surname
    }
    TEST |--||{ QUESTION : contains
    TEST {
        int Id
        int UserId
        DateTime DateTimeStarted
        DateTime DateTimeCompleted
        int NumberCorrect
        int NumberOfQuestions
    }
    QUESTION |o--||{ NOUN : contains
    QUESTION {
        int Id
        int TestId
        string QuestionTest
        tinyint QuestionType
        string CorrectAnswer
        string UserSelectedAnswer
    }    
    NOUN {
        int Id
        tinyint Gender
        string WelshNoun
        string EnglishNoun
    }
```