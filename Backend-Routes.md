# HTML
* `GET / StaticPagesController`

# API Endpoints

## `users`
* `POST /api/users`

  * Creates a new user

## `session`
* `POST /api/session`

  * Login
* `DELETE /api/session`

  * Logout

## `wallets`
* `GET /api/wallets`

  * List all wallets

* `POST /api/wallets`

  * Create a new wallet entry 

## `transactions`
* `GET /api/transactions`

  * List recent activity

* `POST /api/transactions`

  * Create a new transaction

## `follows`
* `GET /api/follows`

  * Retrieve all currency follows for a user

* `POST /api/follows`

  * Create a new currency follow

* `DELETE /api/follows/:id`

  * Delete a currency follow