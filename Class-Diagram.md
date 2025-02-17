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
```