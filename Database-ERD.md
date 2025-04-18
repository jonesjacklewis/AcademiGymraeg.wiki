```mermaid
---
title: Database ERD
---
erDiagram
    USER ||--|{ TEST : takes
    USER {
        long userId
        string emailAddress
        string password
        string forename
        bool admin
        bool instructor
    }
    TEST ||--|{ QUESTION : contains
    TEST {
        Long testId
        ZonedDateTime startTimeStarted
        ZonedDateTime endDateTime
        int numberCorrect
        int numberOfQuestions
        Long userId
    }
    QUESTION }o--|{ NOUN : contains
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