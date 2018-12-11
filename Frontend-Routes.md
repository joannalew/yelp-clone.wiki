## Hierarchy
* Root/App
  * Navbar
    * LeftNav - Write a review
    * RightNav - Log in, Sign up, Profile page
    * Search
  * Main
    * Categories
    * Popular businesses
    * Recent reviews
  * Footer
    * Credits

## Frontend Routes
Path                       | Component         | Details
---------------------------|-------------------|-----------------------
`/`                        | Splash            | Splash view
`/login`                   | SessionForm       | Form for log in
`/signup`                  | SessionForm       | Form for sign up
`/users/:userId`           | UserShow          | User's profile
`/reviews/new`             | ReviewForm        | Create review form
`/reviews/:reviewId`       | ReviewShow        | Review view
`/reviews/:reviewId/edit`  | ReviewForm        | Edit review form
`/businesses`              | BusinessIndex     | All businesses view
`/businesses/:businessId`  | BusinessShow      | Business view
