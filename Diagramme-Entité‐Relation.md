```mermaid
erDiagram
    %% Définition des Entités et de leurs Attributs
    USER {
        int id PK
        string pseudo
        string email
        string password
        string biography
    }

    GAME {
        int id PK
        string name
        string description
        float price
        date release_date
    }

    BASKET {
        int id PK
        float total_amount
        int user_id FK
    }

    LIBRARY {
        int id PK
        int user_id FK
    }

    FOLDER {
        int id PK
        string name
        int library_id FK
    }

    TAG {
        int id PK
        string label
    }

    COMMENT {
        int id PK
        string text
        date post_date
        int author_id FK
        int game_id FK
    }

    SUCCESS {
        int id PK
        string name
        string description
        int game_id FK
    }

    COMMUNITY {
        int id PK
        string name
    }

    ACTIVITY {
        int id PK
        int user_id FK
    }

    %% Relations
    USER ||--|| BASKET : "possède"
    USER ||--|| LIBRARY : "possède"
    USER ||--|| ACTIVITY : "génère"
    USER ||--o{ COMMENT : "écrit"
    
    GAME ||--o{ COMMENT : "reçoit"
    GAME ||--o{ SUCCESS : "définit"
    
    LIBRARY ||--o{ FOLDER : "organise en"
    
    %% Relations "Plusieurs-à-Plusieurs"
    BASKET }o--o{ GAME : "contient"
    LIBRARY }o--o{ GAME : "contient"
    FOLDER }o--o{ GAME : "contient"
    GAME }o--o{ TAG : "est catégorisé par"
    COMMUNITY }o--o{ USER : "regroupe"
    
    %% Suivi d'activité
    ACTIVITY }o--o{ GAME : "derniers jeux joués"
    ACTIVITY }o--o{ SUCCESS : "succès déverouillés"
```