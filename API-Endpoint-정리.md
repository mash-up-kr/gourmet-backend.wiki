### BASE URL
- http://220.230.121.118:8080
(언제든지 바뀔 수 있음)
- swagger 문서 : http://220.230.121.118:8080/api/swagger-ui.html 

### Auth
| Method | endpoint |
|----------|----------|
| `POST` | /api/auth/register |
| `POST` | /api/oauth/token |


### User
| Method | endpoint  |
|----------|:-------------|
| `GET` | /api/user/{userId} |
| `POST` | /api/user/{userId}/follow |
| `DELETE` | /api/user/{userId}/follow |
| `GET` | /api/user/{userId}/stamps?count={count}&cursor={curosr} |

### Me
| Method | endpoint |
|----------|:-------------|
| `GET` | /api/me |
| `PUT` | /api/me | 
| `GET` | /api/me/stamps?count={count}&cursor={curosr} |
| `GET` | /api/me/wishlist?count={count}&cursor={curosr} |
| `DELETE` | /api/me/wishlist/{wishId} |


### Review
| Method | endpoint |
|----------|:-------------|
| `GET` | /api/review/{reviewId} |
| `POST` | /api/review/{reviewId}/wish | 


  