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
    QUESTION |o--||{ NOUN : contains
    QUESTION {
        int Id
        int TestId
        string QuestionTest
        tinyint QuestionType
        string CorrectAnswer
        string UserSelectedAnswer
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
    NOUN {
        int Id
        tinyint Gender
        string WelshNoun
        string EnglishNoun
    }
```