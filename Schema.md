## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`first_name`      | string    | not null
`last_name`       | string    | not null
`email`           | string    | not null, indexed, unique
`zip_code`        | string    | not null
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | string    | not null
`updated_at`      | string    | not null   

* users will have many reviews

## `businesses`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`business_name`   | string    | not null, indexed
`address`         | string    | not null
`city`            | string    | not null
`state`           | string    | not null
`zip code`        | string    | not null
`longitude`       | float     | 
`latitude`        | float     | 
`phone`           | string    | 
`website`         | string    | 
`price`           | float     | not null
`created_at`      | string    | not null
`updated_at`      | string    | not null   

* businesses will have many reviews
* businesses will have many business categories

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`body`            | string    | not null
`rating`          | float     | not null
`business_id`     | integer    | not null, foreign key, indexed
`user_id`         | integer    | not null, foreign key, indexed
`created_at`      | string    | not null
`updated_at`      | string    | not null

* indexed `user_id` and `business_id`, the pair are unique
* belongs to a business
* belongs to a user

## `categories`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`category_name`   | string    | not null, indexed, unique

* categories will have many business_categories

## `business_categories`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`category_id`     | integer    | not null, foreign key, indexed
`business_id`     | integer    | not null, foreign key, indexed
`created_at`      | string    | not null
`updated_at`      | string    | not null

* `category_id` references `categories` table
* `business_id` references `business` table
* indexed `category_id` and `business_id`; the pair are unique
* belongs to a business
* belongs to a category