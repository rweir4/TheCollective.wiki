## Users Table
| column name   | date type     | details                   |
| ------------- |:------------- | :-------------------------|
| id            | integer       | not null, primary key     |
| firstname     | string        | not null, indexed         |
| lastname      | string        | not null, indexed         |
| email         | string        | not null, indexed, unique |
| bio           | string        | null                      |
| img_url       | string        | null                      |
| session_token | string        | not null, indexed, unique |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |


## Join Table for collections to pins

| column name   | date type     | details                   |
| ------------- |:------------- | :-------------------------|
| follower_id   | integer       | not null, foreign key     |
| followee_id   | integer       | not null, foreign key     |

* references Users Table
<br />

* has_many followings, collections, referenced by Users Table
* has_many items through collections, referenced by Collections Table
<br />

## Collections Table<br />

| column name   | date type     | details                   |
| ------------- |:------------- | :-------------------------|
| id            | integer       | not null, primary key     |
| title         | string        | not null, indexed         |
| author_id     | integer       | not null, indexed         |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

<br />

* has_many items, referenced by Items Table
* one collection title per author
<br />

## Join Table for collections to pins

| column name   | date type     | details                   |
| ------------- |:------------- | :-------------------------|
| collection_id | integer       | not null, foreign key     |
| item_id       | integer       | not null, foreign key     |

## Items Table<br />

| column name   | date type     | details                   |
| ------------- |:------------- | :-------------------------|
| id            | integer       | not null, primary key     |
| description   | text          | not null                  |
| img_url       | string        | not null                  |
| collection_id | integer       | not null, indexed         |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |
<br />

* collection_id references Collections Table