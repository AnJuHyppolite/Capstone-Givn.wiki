USERS:

| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| email  | VARCHAR(100)  | unique |
| pw_hash  | TEXT  | not null |
| name  | VARCHAR(100)  | not null | 


POSTS:

| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| title  | VARCHAR(50)  | not null |
| location  | TEXT  | not null |
| content  | VARCHAR(100)  | not null | 
| category  | VARCHAR(20)  | not null | 
| photo  | VARCHAR(20)  | not null |
| content  | VARCHAR(100)  | not null | 
| user_id  | INT  | f_key: ref (users.id) |
