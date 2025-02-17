```mermaid
---
title: Class Diagram
---
classDiagram
class Noun {
    - int Id
    - String Gender
    - String WelshNoun
    - String EnglishNoun
}
class User {
    - int Id
    - String Email
    - String Password
    - String FirstName
    - String Surname
    + Collection<? extends GrantedAuthority> getAuthorities()
}
class Test {
    - int Id
    - int UserId
    - DateTime DateTimeStarted
    - DateTime DateTimeCompleted
    - List<Questions> Questions
}

class QuestionType {
    <<enumeration>>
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
    - List[String] PotentialAnswers
    - String UserSelectedAnswer
}
```