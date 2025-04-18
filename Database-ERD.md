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
    QUESTION }o--|{ NOUN : pertains_to
    QUESTION {
        Long questionId
        int TestId
        string questionString
        tinyint questionType
        string correctAnswer
        string givenAnswer
        Long nounId
        Long testId
    }    
    NOUN {
        Long nounId
        tinyint gender
        string welshNoun
        string englishNoun
    }
```