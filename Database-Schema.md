## **Users**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| username    | string(30)      | not null, unique       |
| email       | string(256)     | not null, unique |
| hashedPassword | string.binary | not null

## **Tags**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| tagName     | string(100)     | not null              |
| userId      | integer         | not null              |

* userId references Users table

## **Notes**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer     | not null, primary key |
| greeting    | string(100) | null                  |
| closing     | string(100) | null                  |
| note        | text        | not null              |
| background  | string(250) | not null              |
| createdAt   | datetime    | not null              |
| updatedAt   | datetime    | not null              |
| tagId       | integer     | null                  |
| userId      | integer     | not null              |

* tagId references Tags table
* userId references Users table

# BONUS

## **Playlist Notes**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer     | not null, primary key |
| title       | string(50)  | not null              |
| greeting    | string(100) | null                  |
| closing     | string(100) | null                  |
| note        | text        | not null              |
| background  | string(250) | not null              |
| spotifyLink | string(256) | not null              |
| createdAt   | datetime    | not null              |
| updatedAt   | datetime    | not null              |
| tagId       | integer     | null                  |
| userId      | integer     | not null              |

* tagId references Tags table
* userId references Users table

## **Video Notes**
|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer     | not null, primary key |
| title       | string(50)  | not null              |
| greeting    | string(100) | null                  |
| closing     | string(100) | null                  |
| note        | text        | not null              |
| background  | string(250) | not null              |
| videoLink   | string(256) | not null              |
| createdAt   | datetime    | not null              |
| updatedAt   | datetime    | not null              |
| tagId       | integer     | null                  |
| userId      | integer     | not null              |

* tagId references Tags table
* userId references Users table

# EXTRA BONUS: 

## **Email Notes**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| userQuote   | string(256)     | not null              |
| frequency   | integer         | not null              |
| userId      | integer         | not null              |

* userId references Users table
* frequency given as an option of 1-7 days 