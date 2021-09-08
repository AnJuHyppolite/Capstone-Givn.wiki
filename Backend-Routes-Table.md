| HTTP Method  | Controller | Action | URL |
| ------------- | ------------- | ------------- | ------------- |
| POST  | Users  | CREATE | /users |
| GET  | Users  | SHOW | /users/:id |
| POST  | Items  | CREATE | /items |
| GET  | Items  | INDEX | /items |
| GET  | Items  | SHOW | /items/:id |
| DELETE  | Items  | DESTROY | /items/:id |
| PUT  | Items  | UPDATE | /items/:id |
| GET | User_items | INDEX | /users/:user_id/items|
| GET | User_items | SHOW | /users/:user_id/items/:item_id|
| PUT | User_items | UPDATE | /users/:user_id/items/:item_id|
| POST | User_items | CREATE | /users/:user_id/items|
| DELETE | User_items | DESTROY | /users/:user_id/items/:item_id|
| GET | transactions | INDEX | /users/:user_id/transactions |
| POST | transactions | CREATE | /users/:user_id/transactions |