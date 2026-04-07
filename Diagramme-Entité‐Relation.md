```mermaid
erDiagram
    USER ||--o{ BASKET : places
    BASKET ||--|{ GAME : contains
    SHOP ||--|{ GAME : contains
    USER ||..|| PSEUDO : has
    USER ||..|| ACTIVITY : perform
    USER ||--|| SHOP : visit
    GAME ||--o{ COMMENT : is_describe_by
```