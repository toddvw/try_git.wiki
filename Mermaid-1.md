Welcome to the hello-world wiki!

``` mermaid
classDiagram
  Title -- Genre
  Title *-- Season
  Title *-- Review
  Title o-- Actor

  Season *-- Episode
```

OK, let's try another one

``` mermaid
classDiagram
  Fund *-- Investor: has
```

``` mermaid
classDiagram 
  Title -- Genre
  Title *-- Season
  Title *-- Review
  Title o-- Actor

  TV Show --|> Title
  Short --|> Title
  Film --|> Title

  Season *-- Review
  Season *-- Episode

  Episode *-- Review
```

``` mermaid
classDiagram 
  Title -- Genre: is associated with
  Title *-- Season: has
  Title *-- Review: has
  Title o-- Actor: features

  TV Show --|> Title: implements
  Short --|> Title: implements
  Film --|> Title: implements

  Viewer --> Title: watches

  Season *-- Review: has
  Season *-- Episode: contains

  Episode *-- Review: has

```

``` mermaid
---
title: Streamy Domain Model
---
classDiagram 
  
  
  Title "1..*" -- "1..*" Genre: is associated with
  %% Added to improve readability
  Title: \n\n
  Title "1" *-- "0..*" Season: has
  link Title "http://www.example.com" _blank
  Title "1" *-- "0..*" Review: has
  Title "0..*" o-- "1..*" Actor: features

  TV Show --|> Title: implements
  Short --|> Title: implements
  Film --|> Title: implements

  Viewer "0..*" --> "0..*" Title: watches

  Season "1" *-- "1..*" Review: has
  Season "1" *-- "1..*" Episode: contains

  Episode "1" *-- "0..*" Review: has

```
