### Auth
| Method | endpoint |
|----------|----------|
| `POST` | /auth/register |
| `POST` | /auth/login |
| `POST` | /auth/refresh |

### User
| Method | endpoint  |
|----------|:-------------|
| `GET` | /user/{userId} |
| `POST` | /user/{userId}/follow |
| `DELETE` | /user/{userId}/follow |
| `GET` | /user/{userId}/stamps?count={count}&cursor={curosr} |

### Me
| Method | endpoint |
|----------|:-------------|
| `GET` | /me |
| `PUT` | /me | 
| `GET` | /me/stamps?count={count}&cursor={curosr} |
| `GET` | /me/wishlist?count={count}&cursor={curosr} |
| `DELETE` | /me/wishlist/{wishId} |


### Review
| Method | endpoint |
|----------|:-------------|
| `GET` | /review/{reviewId} |
| `POST` | /review/wish | 


  