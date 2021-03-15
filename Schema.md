# Mindset Database Schema

### Users
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          | 
| username         | string    | not null, unique, indexed      |
| email            | string    | not null, unique, indexed      |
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
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* meditation_title, unique: true
* meditation_url, unique: true

### Packs 
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| category         | string    | not null                       |

### Meditation Packs
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| pack_id          | integer   | not null, indexed, foreign key |
| meditation_id    | integer   | not null, indexed, foreign key |

* joins table
* index on pack_id, refers to packs
* index on meditation_id, refers to meditations

### User Packs
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| user_id          | integer   | not null, indexed, foreign key |
| pack_id          | integer   | not null, indexed, foreign key |

* joins table
* index on user_id, refers to users
* index on pack_id, refers to packs