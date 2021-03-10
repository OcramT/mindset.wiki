# Mindset Database Schema

### Users
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          | 
| username         | string    | not null, unique, indexed      |
| email.           | string    | not null, unique, indexed      |
| password_digest  | string    | not null                       |
| session_token    | string    | not null, unique, indexed      |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### Articles
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| article_title    | string    | not null, unique               |
| article_url      | string    | not null, unique               |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* article_title, unique: true
* article_url, unique: true

### Meditations
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| meditation_title | string    | not null, unique               |
| duration         | integer   | not null                       |
| completed        | boolean   | not null                       |
| meditation_url   | string    | not null, unique               |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* meditation_title, unique: true
* meditation_url, unique: true

### User Meditations
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| user_id          | integer   | not null, indexed, foreign key |
| meditation_id    | integer   | not null, indexed, foreign key |

* index on user_id, refers to users
* index on meditation_id, refers to meditations