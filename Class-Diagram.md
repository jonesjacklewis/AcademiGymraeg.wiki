```mermaid
---
title: Class Diagram
---
classDiagram
class Gender {
    <<enum>>
    Masculine
    Feminine
    Plural
}
class Noun {
    - int Id
    - Enum[Gender] Gender
    - String WelshNoun
    - String EnglishNoun
}
class User {
    - int Id
    - String Email
    - String Password
    - String FirstName
    - String Surname
    + Collection[? extends GrantedAuthority] getAuthorities()
}
class Test {
    - int Id
    - int UserId
    - DateTime DateTimeStarted
    - DateTime DateTimeCompleted
}

class QuestionType {
    <<enum>>
    EnglishToWelsh
    WelshToEnglish
    WelshGender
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