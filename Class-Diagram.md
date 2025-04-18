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
    - Boolean admin
    - Boolean instructor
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
    ENGLISH_TO_WELSH
    WELSH_TO_ENGLISH
    GENDER
}

class Question {
    - int questionId
    - Noun noun
    - Test test
    - String questionString
    - Enum[QuestionType] questionType
    - String correctAnswer
    - String givenAnswer
    + Boolean checkAnswer()
}
```