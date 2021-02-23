[Database Schema](https://dbdiagram.io/d/6014a5cc80d742080a386bc0)
# Users Table

| Column Name  | Data Type   | Details               |
|--------------|-------------|-----------------------|
| id           | SERIAL      | not null, primary key |
| username     | STRING(25)  | not null, unique      |
| email        | STRING(50)  | not null, unique      |
| password     | STRING(50)  | not null              |
| profileImage | STRING(100) |                       |
| createdAt    | DATE        | not null              |
| updatedAt    | DATE        | not null              |


# Songs Table
| Column Name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | SERIAL      | not null, primary key |
| userId      | INT         | not null, foreignKey  |
| title       | STRING(50)  | not null              |
| image       | STRING(50)  | not null              |
| audioFile   | STRING(100) | not null              |
| createdAt   | DATE        | not null              |
| updatedAt   | DATE        | not null              |

# Comments Table
| Column Name | Data Type   | Details               |
|-------------|-------------|-----------------------|
| id          | SERIAL      | not null, primary key |
| userId      | INT         | not null, foreignKey  |
| songId      | STRING(50)  | not null              |
| content     | STRING(500) | not null              |
| createdAt   | DATE        | not null              |
| updatedAt   | DATE        | not null              |

# Likes Table

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| userId      | INT       | not null, foreignKey  |
| songId      | INT       | not null, foreignKey  |
| createdAt   | DATE      | not null              |
| updatedAt   | DATE      | not null              |

# Playlists Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| title       | STRING    | not null              |
| songId      | INT       | not null, foreignKey  |
| createdAt   | DATE      | not null              |
| updatedAt   | DATE      | not null              |

# Playlist_Songs Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | SERIAL    | not null, primary key |
| songId      | INT       | not null, foreignKey  |
| playlistId  | INT       | not null, foreignKey  |
| createdAt   | DATE      | not null              |
| updatedAt   | DATE      | not null              |
