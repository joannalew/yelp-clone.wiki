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

## `businesses`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`business_name`   | string    | not null
`address`         | string    | not null
`city`            | string    | not null
`state`           | string    | not null
`zip code`        | string    | not null
`longitude`       | float     | 
`latitude`        | float     | 
`phone`           | string    | 
`website`         | string    | 
`price`           | integer   | foreign key
`created_at`      | string    | not null
`updated_at`      | string    | not null   

## `prices`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer    | not null, primary key
`min_cost`        | integer    | not null
`max_cost`        | integer    | not null

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`body`            | string    | not null
`business_id`     | string    | not null, foreign key, indexed
`user_id`         | string    | not null, foreign key, indexed
`created_at`      | string    | not null
`updated_at`      | string    | not null

## `categories`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`category_name`   | string    | not null, indexed, unique

## `business_categories`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`category_id`     | string    | not null, foreign key, indexed
`business_id`     | string    | not null, foreign key, indexed
`created_at`      | string    | not null
`updated_at`      | string    | not null

## `images`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`path`            | string    | not null
`created_at`      | string    | not null
`updated_at`      | string    | not null