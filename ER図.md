
```mermaid
erDiagram
    USER {
        int id PK
        string name
        string email
        datetime created_at
    }
    
    PODCAST_EPISODE {
        int id PK
        string title
        string description
        date release_date
    }

    ISSUE {
        int id PK
        string title
        string description
        string status
        datetime created_at
        int user_id FK
        int podcast_episode_id FK
    }

    PULL_REQUEST {
        int id PK
        string title
        string description
        string status
        datetime created_at
        int issue_id FK
        int user_id FK
    }

    USER ||--o{ ISSUE : creates
    PODCAST_EPISODE ||--o{ ISSUE : contains
    ISSUE ||--o{ PULL_REQUEST : has
    USER ||--o{ PULL_REQUEST : submits
```