# Reference for the DB Banking API

Base URL when running locally: `http://localhost:8081/api`

The backend serves documentation you can try out at `/swagger-ui.html`
(the OpenAPI JSON lives at `/v3/api-docs`).

## Conventions

- Unless stated otherwise, bodies of requests and responses are JSON (`Content-Type: application/json`).
- Amounts of money are JSON numbers with two decimal places or fewer (`125.50`, for instance).
- Timestamps are instants in UTC written in ISO-8601 (`2026-09-24T14:03:11.123Z`, for instance).
- Endpoints that need authentication expect `Authorization: Bearer <accessToken>`.
- Endpoints with pages take `page` (counted from 0, `0` by default) and `size` (`20` by default, `100` at most)
  and answer with a `PageResponse`:

```json
{ "content": [ ... ], "page": 0, "size": 20, "totalElements": 42, "totalPages": 3 }
```

### Errors

Errors follow RFC 7807 as `application/problem+json`:

```json
{
  "type": "about:blank",
  "title": "Unprocessable Entity",
  "status": 422,
  "detail": "Insufficient funds",
  "instance": "/api/accounts/3/withdraw",
  "errors": { "amount": "must be greater than 0" }
}
```

`errors` appears only when validating the request fails (status `400`).

| Meaning | Status |
|---------|-------:|
| The request is malformed or fails validation (the `errors` map is filled in) | 400 |
| The token is missing, invalid or expired, or the login credentials are wrong | 401 |
| Authenticated, yet not permitted (the account of a different customer, say) | 403 |
| No such resource | 404 |
| A conflict (the email is registered already, an idempotency key is reused with another payload, or an update happened concurrently) | 409 |
| A business rule is broken (funds are insufficient, the account is frozen, the daily limit is reached, ...) | 422 |
| Login is locked for a while after several failed attempts in a row | 423 |

## Types of data

### UserResponse
```json
{ "id": 1, "email": "alex@example.com", "fullName": "Alex Martin", "role": "CUSTOMER", "createdAt": "..." }
```
`role` takes the value `CUSTOMER` or `ADMIN`.

### AuthResponse
```json
{ "accessToken": "eyJ...", "tokenType": "Bearer", "expiresAt": "...", "user": { UserResponse } }
```

### AccountResponse
```json
{
  "id": 3,
  "accountNumber": "100000000017",
  "nickname": "Everyday",
  "type": "CHECKING",
  "currency": "CAD",
  "balance": 1520.35,
  "status": "ACTIVE",
  "interestRate": 0.00,
  "dailyWithdrawalLimit": 5000.00,
  "withdrawnToday": 120.00,
  "ownerId": 2,
  "ownerName": "Alex Martin",
  "ownerEmail": "alex@example.com",
  "createdAt": "...",
  "updatedAt": "...",
  "closedAt": null
}
```
- `type`: `CHECKING` | `SAVINGS`
- `currency`: `CAD` | `USD`
- `status`: `ACTIVE` | `FROZEN` | `CLOSED`
- `interestRate`: the yearly rate, as a percentage (interest on savings accrues every month).
- `withdrawnToday`: the total of today's withdrawals and outgoing transfers (UTC), which counts towards `dailyWithdrawalLimit`.

### TransactionResponse
```json
{
  "id": 17,
  "reference": "TX-7F3A9C21-B4D5-4AB6-8B4E-C2A9D085D178",
  "type": "TRANSFER_OUT",
  "amount": 200.00,
  "balanceAfter": 1320.35,
  "description": "Rent share",
  "counterpartyAccountNumber": "100000000025",
  "createdAt": "..."
}
```
`type`: `DEPOSIT` | `WITHDRAWAL` | `TRANSFER_IN` | `TRANSFER_OUT` | `INTEREST`.
`amount` is positive in every case; `type` tells the direction.
A new reference is `TX-` followed by a full UUID; older, shorter references stay valid.
Handle references as opaque strings.

## Endpoints

### Auth (public)

| Response | Method | Body | Path |
|----------|--------|------|------|
| HTTP 201 with AuthResponse | POST | `{ "fullName", "email", "password" }` | `/auth/register` |
| HTTP 200 with AuthResponse | POST | `{ "email", "password" }` | `/auth/login` |
| HTTP 200 with UserResponse | GET | – (needs auth) | `/auth/me` |

Rules for passwords: between 8 and 72 characters, including a letter and a digit at the very least.
Five failed logins in a row lock the user out for 15 minutes (`423`).

### Accounts (a customer sees only their own; an admin sees every account)

| Response | Method | Body / Query | Path |
|----------|--------|--------------|------|
| HTTP 200 with AccountResponse[] (the caller's accounts, most recent first) | GET | – | `/accounts` |
| HTTP 201 with AccountResponse | POST | `{ "type", "currency", "nickname"?, "initialDeposit"? }` | `/accounts` |
| HTTP 200 with AccountResponse | GET | – | `/accounts/{id}` |
| HTTP 200 with AccountResponse | PATCH | `{ "nickname" }` | `/accounts/{id}` |
| HTTP 200 with AccountResponse | POST | `{ "amount", "description"? }` | `/accounts/{id}/deposit` |
| HTTP 200 with AccountResponse | POST | `{ "amount", "description"? }` | `/accounts/{id}/withdraw` |
| HTTP 200 with AccountResponse | POST | – | `/accounts/{id}/freeze` |
| HTTP 200 with AccountResponse | POST | – | `/accounts/{id}/unfreeze` |
| HTTP 200 with AccountResponse | POST | – | `/accounts/{id}/close` |
| `200` PageResponse&lt;TransactionResponse&gt; (most recent first) | GET | `page`, `size`, `type`?, `from`?, `to`? (dates in ISO form `YYYY-MM-DD`, both ends included) | `/accounts/{id}/transactions` |
| `200` an attachment in `text/csv` | GET | `from`, `to` (dates in ISO form) | `/accounts/{id}/statement` |

Rules of the business:
- No customer may have more than 10 accounts that are open (not closed).
- An account has to be `ACTIVE` for deposits, withdrawals and transfers.
- One transaction may not exceed 1,000,000.00. Amounts have to be > 0, with ≤ 2 decimals.
- `dailyWithdrawalLimit` caps withdrawals and outgoing transfers for each UTC day.
- Closing an account is possible only when its balance is 0.00 exactly, and it cannot be undone.
- Freezing applies only to `ACTIVE` accounts, and unfreezing only to `FROZEN` ones.

### Transfers

| Response | Method | Body / Query | Path |
|----------|--------|--------------|------|
| `200` `{ "accountNumber", "displayName", "currency" }`, where `displayName` is masked, like `"Jordan L."` | GET | `accountNumber` | `/transfers/recipient` |
| HTTP 201 with TransferResponse | POST | `{ "fromAccountId", "toAccountNumber", "amount", "description"? }`, plus an optional `Idempotency-Key` header | `/transfers` |

TransferResponse:
```json
{
  "reference": "TX-7F3A9C21-B4D5-4AB6-8B4E-C2A9D085D178",
  "fromAccount": { AccountResponse },
  "toAccountNumber": "100000000025",
  "amount": 200.00,
  "currency": "CAD",
  "description": "Rent share",
  "createdAt": "..."
}
```
Rules: the caller must own the source, both accounts must be `ACTIVE` and in one currency, and they must be two distinct accounts.
Sending a request again with an `Idempotency-Key` already used gives back the reference and
details of the first transfer (`201`), and no money moves a second time. `fromAccount` shows the source account as it is now,
so later activity may have changed its balance, status or nickname. The `balanceAfter` of the ledger entry,
which never changes, holds the balance right after the first transfer.

Keys belong to the authenticated user, and keys that succeeded are kept forever.
Requests sharing a key at the same moment wait on the first transaction, then either replay or get
`409` when the payload is different. The scale of amounts is normalised (`40` is the same as `40.00`); the source,
the destination and the description all feed into the hash. A failed transfer rolls back both legs of the ledger
as well as the key, so it can be retried later once the business condition is fixed. Transfers
sent with no key, and the other endpoints that move money, offer no deduplication of retries.

### Admin (only for role `ADMIN`)

| Response | Method | Query | Path |
|----------|--------|-------|------|
| `200` `{ "totalCustomers", "totalAccounts", "activeAccounts", "frozenAccounts", "closedAccounts", "depositsByCurrency": { "CAD": 1234.56 } }` | GET | – | `/admin/stats` |
| `200` PageResponse&lt;AccountResponse&gt; | GET | `q`? (the account number, the owner's name or the email), `status`?, `page`, `size` | `/admin/accounts` |
| `200` PageResponse&lt;UserResponse&gt; | GET | `q`?, `page`, `size` | `/admin/users` |
| `200` `{ "accountsCredited", "totalInterest": { "CAD": 12.34 }, "runAt" }` | POST | – | `/admin/interest/run` |

On any account, admins call the usual `/accounts/{id}/...` endpoints (freeze, unfreeze, close, transactions).

## Credentials for the demo (dev profile only)

| Password | Email | Role |
|----------|-------|------|
| `Admin123!` | `admin@dbbank.dev` | Admin |
| `Password123!` | `alex@example.com` | Customer |
| `Password123!` | `jordan@example.com` | Customer |
