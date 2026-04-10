```mermaid
erDiagram
    %% --- Tables Principales ---
    UTILISATEUR {
        int id PK
        varchar(50) pseudo
        varchar(100) email
        varchar(255) password_hash
        text biographie
        int age
        timestamp date_inscription
    }

    JEU {
        int id PK
        varchar(150) titre
        text description
        decimal(10_2) prix
        date date_sortie
        int age_minimum
        varchar(255) image_couverture
    }

    CATEGORIE {
        int id PK
        varchar(50) nom
    }

    %% --- Tables Dépendantes ---
    SUCCES {
        int id PK
        int jeu_id FK
        varchar(100) nom
        text description
    }

    COMMENTAIRE {
        int id PK
        int utilisateur_id FK
        int jeu_id FK
        text contenu
        int upvotes
        int downvotes
        timestamp date_publication
    }

    %% --- Tables de Liaison (Many-to-Many) ---
    BIBLIOTHEQUE {
        int utilisateur_id FK
        int jeu_id FK
        timestamp date_achat
        int temps_jeu_minutes
    }

    LISTE_SOUHAITS {
        int utilisateur_id FK
        int jeu_id FK
        timestamp date_ajout
    }

    JEU_CATEGORIE {
        int jeu_id FK
        int categorie_id FK
    }

    UTILISATEUR_SUCCES {
        int utilisateur_id FK
        int succes_id FK
        timestamp date_deblocage
    }

    CONTACTS {
        int utilisateur_id_1 FK "Demandeur"
        int utilisateur_id_2 FK "Receveur"
        varchar(20) statut
        timestamp date_demande
    }

    %% --- Définition des Relations ---
    
    %% Un utilisateur possède des jeux (via Bibliothèque)
    UTILISATEUR ||--o{ BIBLIOTHEQUE : "possède dans sa"
    JEU ||--o{ BIBLIOTHEQUE : "est contenu dans"

    %% Un utilisateur a des jeux dans sa liste de souhaits
    UTILISATEUR ||--o{ LISTE_SOUHAITS : "ajoute à"
    JEU ||--o{ LISTE_SOUHAITS : "figure dans"

    %% Un utilisateur écrit des commentaires sur des jeux
    UTILISATEUR ||--o{ COMMENTAIRE : "rédige"
    JEU ||--o{ COMMENTAIRE : "reçoit"

    %% Un jeu propose des succès
    JEU ||--o{ SUCCES : "propose"

    %% Un utilisateur débloque des succès
    UTILISATEUR ||--o{ UTILISATEUR_SUCCES : "débloque"
    SUCCES ||--o{ UTILISATEUR_SUCCES : "est débloqué par"

    %% Catégorisation des jeux
    JEU ||--|{ JEU_CATEGORIE : "appartient à"
    CATEGORIE ||--|{ JEU_CATEGORIE : "caractérise"

    %% Liste de contacts (Auto-jointure)
    UTILISATEUR ||--o{ CONTACTS : "envoie demande"
    UTILISATEUR ||--o{ CONTACTS : "reçoit demande"
```