## `users`

| column name       | data type | details|
| -------------     |-----------| ------ |
| `id`              | int       | not null, primary key |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null |
| `updated_at`      | datetime  | not null |
* index on `email, unique: true`
* index on `session_token, unique: true`

## `transactions`

| column name       | data type | details|
| -------------     |-----------| ------ |
| `id`              | int       | not null, primary key |
| `wallet_id`       | string    | not null, indexed, foreign key |
| `amount`          | float     | not null |
| `created_at`      | datetime  | not null |
* `wallet_id` references `wallets`
* index on `wallet_id`

## `wallets`

| column name       | data type | details|
| -------------     |-----------| ------ |
| `id`              | int       | not null, primary key |
| `user_id`         | int       | not null, indexed, foreign key |
| `currency`        | string    | not null |
| `balance`         | float     | not null |
| `created_at`      | datetime  | not null |
| `updated_at`      | datetime  | not null |
* `user_id` references `users`
* index on `user_id`
* index on `currency`

## `cryptocurrencies`

| column name       | data type | details|
| -------------     |-----------| ------ |
| `id`              | int       | not null, primary key |
| `name`            | string    | not null, indexed |
| `symbol`          | string    | not null, indexed |
* index on `name`
* index on `symbol`

## `prices`

| column name        | data type | details|
| ---------------    |-----------| ------ |
| `id`               | int       | not null, primary key |
| `cryptocurrency_id`| int       | not null, indexed, foreign key |
| `open`             | float     | not null |
| `high`             | float     | not null |
| `low`              | float     | not null |
| `close`            | float     | not null |
| `price_date`       | date      | not null |
| `created_at`       | datetime  | not null |
| `updated_at`       | datetime  | not null |
* `cryptocurrency_id` references `cryptocurrencies`
* index on `cryptocurrency_id`

## `follows`

| column name         | data type | details|
| -------------       |-----------| ------ |
| `id`                | int       | not null, primary key |
| `user_id`           | int       | not null, indexed, foreign key |
| `cryptocurrency_id` | int       | not null, indexed, foreign key |
| `created_at`        | datetime  | not null |
* `user_id` references `users`
* `cryptocurrency_id` references `cryptocurrencies`
* index on `[:user_id, :cryptocurrency_id], unique: true`