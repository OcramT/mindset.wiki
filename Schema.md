# Mindset Database Schema

### users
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

### meditations
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| title            | string    | not null, unique               |
| category         | string    |                                |
| url              | string    | not null, unique               |
| duration         | integer   | not null                       |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* meditation_title, unique: true
* meditation_url, unique: true

### packs 
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| pack_name        | string    | not null, unique               |
| category         | string    | not null, unique               |

### meditation_packs
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| pack_id          | integer   | not null, indexed, foreign key |
| meditation_id    | integer   | not null, indexed, foreign key |

* index on pack_id, refers to packs
* index on meditation_id, refers to meditations

### user_packs
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| user_id          | integer   | not null, indexed, foreign key |
| pack_id          | integer   | not null, indexed, foreign key |

* index on user_id, refers to users
* index on pack_id, refers to packs

### completed_meditations
| Column           | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| user_id          | integer   | not null, indexed, foreign key |
| meditation_id    | integer   | not null, indexed, foreign key |
| completed        | boolean   | not null                       |

* index on user_id, refers to users
* index on meditation_id, refers to meditations