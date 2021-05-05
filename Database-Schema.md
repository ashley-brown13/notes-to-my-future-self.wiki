## **Users**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| username    | string(30)      | not null, unique      |
| email       | string(256)     | not null, unique      |
| hashedPassword | string.binary | not null             |

## **Notes**
|Column Name  | Data Type   | Details               |
| ----------- | ----------- | ---------             |
| id          | integer     | not null, primary key |
| title       | string(100) | not null              |
| greeting    | string(100) | null                  |
| closing     | string(100) | null                  |
| note        | text        | not null              |
| background  | string(256) | not null              |
| createdAt   | date        | not null              |
| updatedAt   | date        | not null              |
| spotifyLink | string(256) | null                  |
| videoLink   | string(256) | null                  |
| userId      | integer     | not null, foreign key |

* userId references Users table

## **Tags**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| tagName     | string(100)     | not null              |
| userId      | integer         | not null, foreign key |

* userId references Users table

## **TagsOnNotes**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| noteId      | integer         | not null, primary key, foreign key |
| userId      | integer         | not null, primary key, foreign key |

# EXTRA BONUS: 

## **Email Notes**

|Column Name  | Data Type   | Details   |
| ----------- | ----------- | --------- |
| id          | integer         | not null, primary key |
| userQuote   | string(256)     | not null              |
| frequency   | integer         | not null              |
| userId      | integer         | not null, foreign key |

* userId references Users table
* frequency given as an option of 1-7 days 