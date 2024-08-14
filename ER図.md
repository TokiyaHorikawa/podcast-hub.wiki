
```mermaid
erDiagram
    USER {
        int id PK
        string name
        string email
        datetime created_at
    }
    
    PODCAST_CHANNEL {
        int id PK
        string name
        string description
        datetime created_at
    }

    PODCAST_EPISODE {
        int id PK
        string title
        string description
        date release_date
        int podcast_channel_id FK
    }

    CONTENT_TYPE {
        int id PK
        string name
        string description
    }

    CONTENT {
        int id PK
        string title
        int type_id FK
        string body
        int podcast_episode_id FK
        datetime created_at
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
    PODCAST_CHANNEL ||--o{ PODCAST_EPISODE : hosts
    PODCAST_EPISODE ||--o{ ISSUE : contains
    PODCAST_EPISODE ||--o{ CONTENT : has
    CONTENT ||--|| CONTENT_TYPE : "is a"
    ISSUE ||--o{ PULL_REQUEST : has
    USER ||--o{ PULL_REQUEST : submits

```