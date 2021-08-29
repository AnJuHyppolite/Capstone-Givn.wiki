( we will be using firebase for to keep track of users, emails and passwords. We will also use a local table for users for a few optional fields)

USERS:

| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| email |	VARCHAR(100)	| unique |
| display_name  | VARCHAR(100)  | not null | 
| address  | VARCHAR(100)  | | 


ITEMS:

| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| title  | VARCHAR(50)  | not null |
| description  | VARCHAR(100)  | not null | 
| category  | VARCHAR(30)  | not null |
| location  | TEXT  | not null |
| created_at | TEXT | not null |
| status | TEXT | not null |
| expiration | INT | not null |
| giver_id  | INT  | f_key: ref (users.id) |

TRANSACTIONS:

| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| time | TEXT | not null |
| getter_id | INT | f_key: ref (users.id) |
| item_id  | INT  | f_key: ref (items.id) |

CATEGORIES:
| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| category | VARCHAR(30) | not null |
| item_id  | INT  | f_key: ref (items.id) |



PHOTOS:
 
| Column Name  | Datatype | Constraints | 
| ------------- | ------------- | ------------- |
| photo_url  | VARCHAR(50)  | not null |
| item_id  | INT  | f_key: ref (items.id) |