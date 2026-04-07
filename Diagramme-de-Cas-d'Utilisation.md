```mermaid
flowchart LR
    %% Styles par défaut pour garantir que tout texte non ciblé soit noir
    classDef default color:#000
    
    %% Styles des acteurs et des cas d'utilisation
    classDef visiteur fill:#F0F8FF,stroke:#333,stroke-width:2px,color:#000
    classDef joueur fill:#87CEFA,stroke:#333,stroke-width:2px,color:#000
    classDef studio fill:#FFB6C1,stroke:#333,stroke-width:2px,color:#000
    classDef admin fill:#D3D3D3,stroke:#333,stroke-width:2px,color:#000
    classDef usecase fill:#FFFFFF,stroke:#333,stroke-width:1px,color:#000

    %% Définition des Acteurs (cercles)
    V((Visiteur)):::visiteur
    J((Joueur)):::joueur
    S((Studio)):::studio
    A((Admin Steam)):::admin

    %% Héritage (Joueur hérite de Visiteur)
    J -. "hérite de" .-> V

    %% Délimitation du Système Steam
    subgraph Steam ["Système Steam"]
        direction TB

        subgraph Magasin ["Magasin"]
            UC1([Parcourir le catalogue]):::usecase
            UC1b([Filtrer par catégorie]):::usecase
            UC1c([Afficher le détail d'un jeu]):::usecase
            UC1d([Ajouter au panier]):::usecase
            UC1e([Accéder au panier]):::usecase
            UC1f([Accéder à la liste de souhaits]):::usecase
            UC2([Acheter un jeu]):::usecase
            UC3([Effectuer un paiement]):::usecase
            UC4([Vérifier l'âge]):::usecase
            UC5([Consulter actualités/classements]):::usecase
            UC7([Accéder boutique de points]):::usecase
            UC6([Recommandations personnalisées]):::usecase
        end

        subgraph Bibliotheque ["Bibliothèque & Profil"]
            UC8([Accéder à sa bibliothèque]):::usecase
            UC9([Installer un jeu]):::usecase
            UC10([Lancer un jeu]):::usecase
            UC11([Consulter succès/activité]):::usecase
            UC13([Gérer inventaire & profil]):::usecase
            UC12([Synchroniser les sauvegardes cloud]):::usecase
        end

        subgraph Communaute ["Communauté"]
            UC17([Participer aux discussions]):::usecase
            UC18([Accéder au Workshop/Marché]):::usecase
            UC21([Rejoindre un groupe]):::usecase
            UC22([Rédiger un avis]):::usecase
            UC23([Signaler un contenu inapproprié]):::usecase
        end

        subgraph Gestion ["Gestion & Modération"]
            UC27([Publier / Mettre à jour un jeu]):::usecase
            UC29([Modérer le contenu]):::usecase
            UC30([Gérer les signalements]):::usecase
            UC31([Analyser statistiques]):::usecase
        end
    end

    %% Couleurs des packages / sous-graphes (accessibilité et polices en noir)
    style Steam fill:none,stroke:#000,stroke-width:2px,color:#000
    style Magasin fill:#E3F2FD,stroke:#333,stroke-width:1px,color:#000
    style Bibliotheque fill:#E8F5E9,stroke:#333,stroke-width:1px,color:#000
    style Communaute fill:#FFF3E0,stroke:#333,stroke-width:1px,color:#000
    style Gestion fill:#FFEBEE,stroke:#333,stroke-width:1px,color:#000

    %% Relations pour le Visiteur
    V --> UC1
    V --> UC1b
    V --> UC1c
    V --> UC5
    V --> UC6

    %% Relations pour le Joueur
    J --> UC1d
    J --> UC1e
    J --> UC1f
    J --> UC2
    J --> UC7
    J --> UC8
    J --> UC9
    J --> UC10
    J --> UC11
    J --> UC12
    J --> UC13
    J --> UC17
    J --> UC18
    J --> UC21
    J --> UC22
    J --> UC23

    %% Relations pour le Studio et l'Admin
    S --> UC27
    A --> UC29
    A --> UC30
    A --> UC31

    %% Relations complexes (Include / Extend)
    UC2 -. "<< include >>" .-> UC3
    UC1c -. "<< include >>" .-> UC4
    UC8 -. "<< include >>" .-> UC9
    UC9 -. "<< include >>" .-> UC10
    UC1 -. "<< extend >>" .-> UC6
    UC22 -. "<< include >>" .-> UC23
    UC27 -. "<< include >>" .-> UC31
    UC30 -. "<< include >>" .-> UC23

    %% Forcer la couleur du texte des liens/flèches en noir
    linkStyle default color:#000
```