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
* foreign key `wallet_id` references table `wallets`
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
* foreign key `user_id` references table `users`
* index on `user_id`
* index on `currency`

## `cryptocurrencies`

| column name       | data type | details|
| -------------     |-----------| ------ |
| `id`              | int       | not null, primary key |
| `name`            | string    | not null, indexed |
| `symbol`          | string    | not null, indexed |
| `logo_url`        | string    | not null |
* index on `name`
* index on `symbol`

## `follows`

| column name         | data type | details|
| -------------       |-----------| ------ |
| `id`                | int       | not null, primary key |
| `user_id`           | int       | not null, indexed, foreign key |
| `cryptocurrency_id` | int       | not null, indexed, foreign key |
| `created_at`        | datetime  | not null |
* foreign key `user_id` references table `users`
* foreign key `cryptocurrency_id` references table `cryptocurrencies`
* index on `[:user_id, :cryptocurrency_id], unique: true`