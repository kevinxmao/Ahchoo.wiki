## `users`

| column | data type | attributes
| ----------- | ----------- | ----------- |
| `id` | bigint | not null, primary key
| `email` | string | not null, indexed, unique
| `first_name`| string | not null
| `last_name`| string | not null
| `password_digest` | string | not null
| `session_token` | string | not null, indexed, unique
| `funds` | integer | not null
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

***

## `tickers`

| column | data type | attributes
| ----------- | ----------- | ----------- |
| `id` | bigint | not null, primary key
| `ticker` | string | not null, indexed, unique
| `company` | string | not null, indexed, unique
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

***

## `portfolios`

| column | data type | attributes
| ----------- | ----------- | ----------- |
| `id` | bigint | not null, primary key
| `user_id` | integer | not null, foreign key, indexed, unique
| `value` | integer | not null
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

***

## `holdings`

| column | data type | attributes
| ----------- | ----------- | ----------- |
| `id` | bigint | not null, primary key
| `portfolio_id` | integer | not null, foreign key, indexed
| `ticker_id` | integer | not null, foreign key, indexed
| `quantity` | integer | not null
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

index on [`portfolio_id`, `ticker_id`]

*** `executions`

| column | data type | attributes
| ----------- | ----------- | ----------- |
| `id` | bigint | not null, primary key
| `ticker_id` | integer | not null, foreign key, indexed
| `user_id` | string | not null, foreign key, indexed
| `quantity` | integer | not null
| `price` | integer | not null
| `type` | string | not null
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

***

## `watchlists`

| column | data type | attributes
| ----------- | ----------- | ----------- |
| `id` | bigint | not null, primary key
| `name` | string | not null, indexed, unique
| `user_id` | string | not null
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

***

## `watchlist_joins`

| column | data type | attributes
| ----------- | ----------- | ----------- |
| `id` | bigint | not null, primary key
| `watchlist_id` | integer | not null, foreign key, indexed
| `ticker_id` | integer | not null, foreign key, indexed
| `created_at` | datetime | not null
| `updated_at` | datetime | not null

index on [`watchlist_id`, `ticker_id`]