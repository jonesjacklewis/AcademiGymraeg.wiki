```mermaid
---
title: Sequence Diagram - Storing tests
---
sequenceDiagram
    Student->>TestController: Click "Take a test"
    TestController->>TestRepository: Create Test 
    TestRepository->>Test: Create Instance
    Test->>QuestionRepository: Create Question
    QuestionRepository->>NounRepository: Retrieve random Noun object
    NounRepostitory->>QuestionRepository: Return Noun object
    QuestionRepository->>Question: Create Instance with Noun object
    Question->>Question: Select random Question Type
    Question->>QuestionRepository: Return Question object
    Test->>QuestionRepository: Create Question
    QuestionRepository->>NounRepository: Retrieve random Noun object
    NounRepostitory->>QuestionRepository: Return Noun object
    QuestionRepository->>Question: Create Instance with Noun object
    Question->>Question: Select random Question Type
    Question->>QuestionRepository: Return Question object
    Test->>Test: Repeat until QuestionRepository holds 20 Question objects
```