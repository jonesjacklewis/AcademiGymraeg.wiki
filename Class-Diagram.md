```mermaid
---
title: Class Diagram
---
classDiagram
class Gender {
    <<enum>>
    MASCULINE
    FEMININE
    PLURAL
}
class Noun {
    - Long nounId
    - Enum[Gender] Gender
    - String WelshNoun
    - String EnglishNoun
}
class User {
    - Long userId
    - String emailAddress
    - String password
    - String forename
    - bool admin
    - bool instructor
    + Collection[? extends GrantedAuthority] getAuthorities()
}
class Test {
    - int testId
    - User user
    - ZonedDateTime startDateTime
    - ZonedDateTime endDateTime
    - int numberCorrect
    - int numberOfQuestions Default 20
}

class QuestionType {
    <<enum>>
    EnglishToWelsh
    WelshToEnglish
    Gender
}

class Question {
    - int Id
    - int TestId
    - String QuestionText
    - QuestionType TypeOfQuestion
    - String CorrectAnswer
    - String UserSelectedAnswer
}
```