( we will be using firebase for to keep track of users, emails and passwords. We will also use a local table for users for a few optional fields)

USERS:

| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| email |	VARCHAR(100)	| unique |
| display_name  | VARCHAR(100)  | not null | 
| address  | VARCHAR(100)  | | 


POSTS:

| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| title  | VARCHAR(50)  | not null |
| description  | VARCHAR(100)  | not null | 
| category  | VARCHAR(20)  | not null |
| location  | TEXT  | not null |
| getter_id | INT | f_key: ref (users.id) |
| parent_post_id | INT | |
| user_id  | INT  | f_key: ref (users.id) |

TRANSACTIONS:

| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| time | TEXT | not null |
| giver_id  | INT  | f_key: ref (users.id)  |
| getter_id | INT | f_key: ref (users.id) |
| post_id  | INT  | f_key: ref (posts.id) |

PHOTOS:
 
| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| photo_url  | VARCHAR(50)  | not null |
| post_id  | INT  | f_key: ref (posts.id) |