```mermaid
classDiagram
direction TB
    class Game {
	-String name
	-String thumbnail
	-String description
	-float price
	-date release_date
	-List~Success~ Successes
	-List~Tag~ Tags
	-List~Comment~ Comments
	-getComments()
    }
    class Tag{
        -String label
    }
    class Library {
	-List~Game~ Games
	-filter(filter)
	-addFolder(folder_name)
    }

    class Folder {
        -String name
        -List~Game~ Games
    }

    class Shop {
	-List~Game~ Games
        -filterView(filter)
    }

    class User {
	-String pseudo
	-String email
	-string password
	-String biography
	-Activity Activity
    }

    class Activity {
	-List~Game~ last_played_games
        -List~Game~ most_played_games
	-List~Success~ Successes
    }

    class Basket {
	-List~Game~ Games    
        -float total_amount
        -add(Game)
        -remove(Game)
        -proceed(Basket)
    }

    class Success {
        -String name
        -String description
        -bool isUnlocked
        -unlock(Success)
    }

    class Comment {
	-String comment
	-String author
	-date post_date
	-post(Comment)
	-remov(Comment)
	-upVote(Comment)
	-downVote(Comment)
    }

    Shop --> Game
    Game --> Comment
    Game --> Tag
    Game --> Success
    User --> Activity
    User --> Basket
    User --> Library
    Library --> Folder
    Folder --> Game
    Basket --> Game
    
```