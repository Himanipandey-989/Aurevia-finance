
# Aurevia - Database ER Diagram

```mermaid
erDiagram
    USER ||--o{ ACCOUNT : owns
    USER ||--o{ CATEGORY : creates
    USER ||--o{ TRANSACTION : records
    USER ||--o{ BUDGET : sets
    USER ||--o{ RECURRING_RULE : creates

    ACCOUNT ||--o{ TRANSACTION : contains
    ACCOUNT ||--o{ RECURRING_RULE : uses

    CATEGORY ||--o{ TRANSACTION : classifies
    CATEGORY ||--o{ BUDGET : applies_to
    CATEGORY ||--o{ RECURRING_RULE : classifies

    USER {
        bigint id PK
        string name
        string email
        string password
    }

    ACCOUNT {
        bigint id PK
        bigint user_id FK
        string account_name
        decimal balance
    }

    CATEGORY {
        bigint id PK
        bigint user_id FK
        string name
        string type
    }

    TRANSACTION {
        bigint id PK
        bigint user_id FK
        bigint account_id FK
        bigint category_id FK
        decimal amount
        string type
        date transaction_date
        string note
        string payment_method
    }

    BUDGET {
        bigint id PK
        bigint user_id FK
        bigint category_id FK
        decimal monthly_limit
        string month
    }

    RECURRING_RULE {
        bigint id PK
        bigint user_id FK
        bigint account_id FK
        bigint category_id FK
        decimal amount
        string frequency
        date next_due_date
    }
```
