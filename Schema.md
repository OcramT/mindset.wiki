# Mindset Database Schema

### Users
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          | 
| username         | string    | not null, unique, indexed      |
| password_digest  | string    | not null                       |
| session_token    | string    | not null, unique, indexed      |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

### Articles
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| title            | string    | not null, unique, indexed      |
| url              | string    | not null, unique, indexed      |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

### Meditations
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| meditation_title | string    | not null, indexed              |
| duration         | integer   | not null, indexed              |
| completed        | boolean   | not null, indexed              |
| url              | string    | not null, unique, indexed      |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

### User Meditations
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| user_id          | integer   | not null, indexed, foreign key |
| meditation_id    | integer   | not null, indexed, foreign key |
