[[https://github.com/Latr21/VAPEUR/blob/main/Docs/diagrammes/class-diagrams/diagramme_classe.svg]]

```mermaid
classDiagram
direction TB

class User {

  - String pseudo
  - String email
  - String password
  - String biography
  - int age
  + login()
  + logout()
}

class Game {
  -String name
  -String thumbnail
  -String description
  -Float price
  -Date release_date
  +getComments()
}

class Comment {
  - String content
  - String author
  - Date post_date
  - int upvotes
  - int downvotes
  + post()
  + remove()
  + upVote()
  + downVote()
}

class Library {
  + addGame(Game)
  + getPlayTime(Game)
}

class Wishlist {
  + add(Game)
  + remove(Game)
}

class Basket {
  - float total_amount
  + add(Game)
  + remove(Game)
  + checkout()
}

class Success {
  - String name
  - String description
  - boolean unlocked
}

class Category {
  - String name
}

User "1" *-- "1" Library : possède
User "1" *-- "1" Wishlist : gère
User "1" -- "1" Basket : utilise
User "1" --> "*" Comment : rédige

Library "1" o-- "*" Game : contient
Wishlist "1" o-- "*" Game : contient
Basket "1" o-- "*" Game : contient

Game "1" o-- "*" Comment : reçoit
Game "*" o-- "*" Category : appartient à
Game "1" *-- "*" Success : propose
```