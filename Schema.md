# Mindset Database Schema

### Users
| Column          | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |

### Articles
| Column | Data Type | Details                   |
|--------|-----------|---------------------------|
| id     | integer   | not null, primary key     |
| title  | string    | not null, unique, indexed |
| url    | string    | not null, unique, indexed |

### Meditations

| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| meditation_title | string    | not null, indexed              |
| user_id          | integer   | not null, indexed, foreign key |
| completed        | boolean   | not null                       |

* user_id references users

### Goals