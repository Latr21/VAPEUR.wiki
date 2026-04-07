```mermaid
classDiagram
direction TB

    class Game {
        -String name
        -String thumbnail
        -String description
        -Float price
        -Date release_date
        -List~Success~ successes
        -List~Tag~ tags
        -List~Comment~ comments
        +getComments() List~Comment~
    }

    class Community {
        -String name
        -List~User~ subscribers
    }

    class Tag {
        -String label
    }

    class Library {
        -List~Game~ games
        -List~Folder~ folders
        +filter(String criteria)
        +addFolder(String folder_name)
    }

    class Folder {
        -String name
        -List~Game~ games
    }

    class Shop {
        -List~Game~ games
        +filterView(String criteria)
    }

    class User {
        -String pseudo
        -String email
        -String password
        -String biography
    }

    class Activity {
        -List~Game~ last_played_games
        -List~Game~ most_played_games
        -List~Success~ unlocked_successes
    }

    class Basket {
        -List~Game~ games
        -Float total_amount
        +add(Game game)
        +remove(Game game)
        +checkout()
    }

    class Success {
        -String name
        -String description
        -Boolean isUnlocked
        +unlock()
    }

    class Comment {
        -String text
        -User author
        -Date post_date
        +post()
        +remove()
        +upVote()
        +downVote()
    }

    %% Relations
    Shop o-- Game : proposes
    Game *-- Comment : contains
    Game o-- Tag : categorized by
    Game *-- Success : defines
    
    User *-- Activity : has
    User *-- Basket : has
    User *-- Library : possesses
    
    Community o-- User : groups
    
    Library *-- Folder : organizes
    Library o-- Game : contains
    Folder o-- Game : contains
    
    Basket o-- Game : contains
    Comment --> User : written by
```