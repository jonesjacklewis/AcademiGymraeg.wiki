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
    - String HashedPassword
    - String FirstName
    - String Surname
    + Collection[? extends GrantedAuthority] getAuthorities()
}
class Test {
    - int Id
    - int UserId
    - DateTime DateTimeStarted
    - DateTime DateTimeCompleted
    - int NumberCorrect
    - int NumberOfQuestions Default 20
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