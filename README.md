# Financial Wallet API (Laravel + Sanctum)

Laravel project for a financial wallet with authentication, secure financial operations, transaction reversal, automated tests, observability, asynchronous queue processing, and a plain HTML/CSS/JS frontend.

## Stack

- PHP 8.3
- Laravel 13
- MySQL 8.4
- Redis 7
- Laravel Reverb (WebSockets)
- Laravel Sanctum (Bearer token)
- Docker (PHP-FPM + Nginx + MySQL + Redis)
- PHPUnit

## Architecture

- `app/Http/Controllers/Api/V1` - API controllers
- `app/Http/Requests` - Input validation
- `app/Services` - Business rules
- `app/Repositories/Contracts` - Data access contracts
- `app/Repositories/Eloquent` - Eloquent implementations
- `app/Exceptions/Finance` - Domain exceptions
- `app/Http/Middleware/RequestLoggingMiddleware.php` - Request observability
- `app/Jobs` - Asynchronous processing of financial operations
- `resources/lang` - API message translations

## Data Modeling

### users

- id
- name
- email (unique)
- password
- timestamps

### wallets

- id
- user_id (unique, FK to users)
- balance
- timestamps

### transactions

- id
- type (`deposit`, `transfer`, `reversal`)
- amount
- sender_wallet_id (nullable)
- receiver_wallet_id (nullable)
- status (`pending`, `completed`, `reversed`)
- idempotency_key (nullable, unique)
- original_transaction_id (nullable, unique)
- created_at

## Business Rules

- A user has one wallet (1:1).
- Transfers validate the balance before debiting.
- Negative balances are not allowed in transfers.
- Deposits, transfers, and reversals are processed asynchronously via queues.
- Operations return `pending` status immediately and are processed in the background.
- Transfers are idempotent when the same `idempotency_key` is sent.
- A reversal creates a new `reversal` transaction.
- A reversal updates the original transaction to `reversed`.
- Reversals are idempotent (repeating the call does not duplicate the effect).
- Financial operations run with `DB::transaction`.
- API messages are translated to Portuguese.

## How to Run with Docker

1. Copy the environment file:

```bash
cp .env.example .env
```

2. Start the containers:

```bash
docker compose up -d --build
```

3. Install dependencies:

```bash
docker compose exec app composer install
```

4. Generate the key and run migrations:

```bash
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate
```

The default environment already uses Redis as the cache, queue, and session backend.

5. Start the queue worker (in another terminal):

```bash
docker compose exec app php artisan queue:work
```

6. Start the Reverb WebSocket server (in another terminal):

```bash
docker compose exec app php artisan reverb:start --host=0.0.0.0 --port=8081
```

7. Access:

- API: `http://localhost:8080/api/v1`
- Frontend: `http://localhost:8080`
- Health check: `http://localhost:8080/up`
- Reverb WebSocket: `ws://localhost:8081`

## Authentication Flow

1. `POST /api/v1/register` creates a user and returns a token.
2. `POST /api/v1/login` authenticates and returns a token.
3. Send the `Authorization: Bearer {token}` header on protected routes.
4. `POST /api/v1/logout` invalidates the current token.

## Endpoints

### Public

- `POST /api/v1/register`
- `POST /api/v1/login`

### Protected (`auth:sanctum`)

- `POST /api/v1/broadcasting/auth`
- `POST /api/v1/logout`
- `GET /api/v1/wallet`
- `POST /api/v1/deposit`
- `POST /api/v1/transfer`
- `POST /api/v1/reverse/{transactionId}`
- `GET /api/v1/transactions`
  - Optional query params:
    - `limit` (integer between 1 and 100, default `20`)
    - `offset` (integer greater than or equal to 0, default `0`)
    - `type` (`deposit`, `transfer`, `reversal`)
    - `status` (`pending`, `completed`, `reversed`)
    - `date` (`YYYY-MM-DD` format, filters by creation date)

## Request/Response Examples

### Registration

Request:

```json
{
  "name": "John",
  "email": "john@example.com",
  "password": "12345678",
  "password_confirmation": "12345678"
}
```

Response `201`:

```json
{
  "success": true,
  "message": "User registered successfully.",
  "data": {
    "user": {
      "id": 1,
      "name": "John",
      "email": "john@example.com"
    },
    "token": "1|..."
  },
  "errors": null
}
```

### Deposit

Request:

```json
{
  "amount": 100.50
}
```

Response `200`:

```json
{
  "success": true,
  "message": "Deposit completed successfully.",
  "data": {
    "id": 10,
    "type": "deposit",
    "amount": "100.50",
    "status": "pending"
  },
  "errors": null
}
```

> **Note**: All financial operations return `pending` status and are processed in the background. The status changes to `completed` after queue processing.
>
> When jobs complete successfully, the backend emits events via Reverb to automatically update the user dashboard.

## Translations

API messages are translated to Portuguese. The language can be configured via the `APP_LOCALE` variable in the `.env` file (default: `pt`).

Translation files: `resources/lang/pt/messages.php` and `resources/lang/en/messages.php`.

### Transfer

Request:

```json
{
  "receiver_user_id": 2,
  "amount": 50.00,
  "idempotency_key": "unique-transfer-key-123"
}
```

The `idempotency_key` property is optional, but when provided it ensures that repeating the same request returns the same transaction instead of duplicating the effect.

### Reversal

Request:

```http
POST /api/v1/reverse/15
Authorization: Bearer {token}
```

## Error Handling

JSON error format:

```json
{
  "success": false,
  "message": "Error message",
  "data": null,
  "errors": {
    "field": ["detail"]
  }
}
```

## Tests

Run:

```bash
docker compose exec app php artisan test
```

Implemented coverage:

- Deposit
- Transfer
- Insufficient balance
- Reversal
- Reversal idempotency

## Observability

- Structured logs for deposit/transfer/reversal operations.
- Error logs with user and transaction context.
- Middleware with request logging and `duration_ms`.
- Diagnostic headers:
  - `X-Request-Id`
  - `X-Response-Time-Ms`

## Frontend

Simple frontend in:

- `resources/views/wallet-app.blade.php`

Features:

- Login
- Registration
- Balance dashboard
- Deposit
- Transfer
- History
- Visual feedback and loader
- Automatic updates via WebSocket after jobs complete
