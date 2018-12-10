## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
Request Type | Path | Details
----------------|-----------|-----------------------
`GET` | `/api/users/:id` | Returns information of user with matching id
`POST` | `/api/users` | Create new user account


### `session`
Request Type | Path | Details
----------------|-----------|-----------------------
`POST` | `/api/session` | Log in to user account
`DELETE` | `/api/session` | Log out of user account

### `restaurant`
Request Type | Path | Details
----------------|-----------|-----------------------
`GET` | `/api/business` | Return all businesses that match specifications
`GET` | `/api/business/:id` | Returns the business with matching id

### `reviews`
Request Type | Path | Details
----------------|-----------|-----------------------
`GET` | `/api/business/:business_id/reviews` | Returns all reviews of a single business
`POST` | `/api/business/:business_id/reviews` | Create new review for a business
`PATCH` | `/api/reviews/:id` | Update review
`DELETE` | `/api/reviews/:id` | Delete review