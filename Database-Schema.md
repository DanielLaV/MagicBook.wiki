<img width="1220" alt="image" src="https://user-images.githubusercontent.com/58845762/153994493-d222cccc-5f23-469b-b2aa-a291e791d253.png">


## Users
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| passwordHash | binary | not null |
| firstName | string | not null | 
| lastName | string | not null |
| house | string | not null |
| bio | text | |
| profileImage | string | |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |


## Posts
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| content | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |  

user_id references users.id

## Comments
| column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| post_id | integer | not null, foreign key |
| content | text | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |  

user_id references users.id  
post_id references posts.id