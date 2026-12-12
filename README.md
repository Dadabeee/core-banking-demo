# DB Core Banking Demo

## One transfer from four requests

For the same transfer of CAD $25, four requests in parallel reuse a single key for retries. The demos recorded in CI
on PostgreSQL 16 and 17 end with **Alice/Bob: $100/$0 → $75/$25**,
a single reference for the transfer, a single debit and a single credit.

Script for the demo: [scripts/demo_api.py](scripts/demo_api.py). The failing test, the fix to the order of locks and
the passing run in CI were recorded in the history of an earlier repository, which this copy does not carry over.

### Trying it locally

From a checkout, start the API for development, which is disposable, with Java 21 (H2 with data for the demo that is seeded):

```bash
cd backend/account-serv
./mvnw spring-boot:run
```

In another terminal, from the root of the repository, with Python 3.10 or newer:

```bash
python3 scripts/demo_api.py
```

Customers and accounts for the demo are created fresh by the script, so do not point it at a database that is real.
For setting up PostgreSQL and for the URL of the API in Docker, see [Running locally](#running-locally).
The quick start locally uses H2, while the evidence on PostgreSQL comes from the run in CI that was linked before.

The fix serializes **transfers that are keyed, for each customer**, and this includes transfers of that
customer that are unrelated. The lock is coarse on purpose, and it is not a claim that the project is ready for
banking in production.

---

An online core banking demo, full stack, built with **Spring Boot 4 on Java 21** and **Angular 21**.
Customers can register, open accounts for chequing and savings, move money, send transfers and download
statements. Staff in operations get a console for the back office to search customers and accounts and to freeze
accounts and run interest every month.

This project aims to model the behaviour of a service for core banking that is real: every change of a balance
is recorded in a ledger that is immutable, moving money is safe when there is concurrency and when clients retry,
and rules of the business are enforced by the server.

---

## Features

**Customers**

- Registration together with login, with bearer tokens of JWT, passwords hashed with BCrypt, and lockout after 5 attempts that fail
- Opening accounts for chequing or savings in CAD or USD, with a deposit at the start that is optional
- Deposits and withdrawals that carry descriptions, and a limit on withdrawals each day for each account
- Transfers to any account held in the bank, with confirmation of the payee (the name of the recipient is masked) and
  protection by `Idempotency-Key` against submitting twice
- History of transactions, with filters on type and date, and with pagination
- Statements in CSV for any range of dates, up to one year
- Renaming, freezing or unfreezing, and closing accounts, where closing requires that the balance is zero

**Back office (role ADMIN)**

- Statistics of the portfolio: customers, accounts by status, and deposits for each currency
- Searching all accounts, by number, name of the owner, email and status, and all users
- Acting on the account of any customer: freeze, unfreeze, close, and view the history
- Triggering the run of interest on savings each month, which is also scheduled for the 1st of every month

**Engineering**

- A ledger in the style of double entry, where transfers write two entries that share one reference, and each stores the
  balance as it runs
- Locks on rows of accounts that are pessimistic, taken in ascending order of id, and a check constraint in the DB that forbids
  balances that are negative
- A check digit by Luhn on account numbers of 12 digits, to catch typos
- Errors in RFC 7807 `application/problem+json` everywhere, including failures of security
- A schema managed by Flyway, which Hibernate validates at startup
- Documentation with OpenAPI and Swagger UI
- Images for Docker, a stack in docker-compose with PostgreSQL, and CI with GitHub Actions

---

## Architecture

```
core-banking-demo/
├── backend/account-serv/            Spring Boot API
│   └── src/main/java/com/eqbank/accountserv/
│       ├── domain/                  JPA entities (User, Account, Transaction, ...)
│       ├── repository/              Spring Data repositories + specifications
│       ├── service/                 Business logic (ledger, transfers, interest, auth)
│       ├── security/                JWT issuing/validation, security filter chain
│       ├── web/                     REST controllers
│       ├── dto/                     Request/response records
│       ├── exception/               Domain exceptions + problem-detail mapping
│       ├── bootstrap/               Demo data seeder (dev)
│       └── config/                  Typed configuration, OpenAPI, SPA fallback
│   ├── src/main/java/db/migration/       Java Flyway upgrade guard
│   └── src/main/resources/db/migration/   SQL Flyway migrations
├── frontend/eq-banking-web/         Angular single-page app
├── docs/API.md                      API reference
├── docker-compose.yml               PostgreSQL + API + UI
└── .github/workflows/ci.yml         CI pipeline
```

| Technology | Layer |
|----------|----------|
| Java 21 with Spring Boot 4, Spring MVC, Spring Security (an OAuth2 resource server, JWT with HS256), and Bean Validation | API |
| Spring Data JPA with Hibernate 7, Flyway, H2 for dev and test, PostgreSQL for prod | Data |
| springdoc-openapi (Swagger UI) | Docs |
| Angular 21 (standalone components, signals), TypeScript, SCSS | Frontend |
| JUnit 5, Spring MockMvc, AssertJ and Mockito; tests of concurrency on real PostgreSQL; Vitest for Angular | Tests |
| Docker, docker-compose, nginx, GitHub Actions | Delivery |

---

## Running locally

### Prerequisites

- Java 21
- Node.js 22 or newer, plus npm

### Backend (profile dev, H2 in memory with data for the demo)

```bash
cd backend/account-serv
./mvnw spring-boot:run
```

- The API is at http://localhost:8081/api.
- Swagger UI is at http://localhost:8081/swagger-ui.html.
- The console for H2 is at http://localhost:8081/h2-console, with JDBC URL `jdbc:h2:mem:dbbank` and user `sa`.

### Frontend

```bash
cd frontend/eq-banking-web
npm ci
npm start
```

Then open http://localhost:4200.

### Accounts for the demo (only in the dev profile)

| Password | Email | Role |
|----------|----------|----------|
| `Admin123!` | `admin@dbbank.dev` | Admin |
| `Password123!` | `alex@example.com` | Customer |
| `Password123!` | `jordan@example.com` | Customer |
| `Password123!` (has a frozen account) | `priya@example.com` | Customer |

About 90 days of history are created by the seeder: payroll, rent, groceries, bills, transfers for
auto-savings, transfers between customers, and interest every month.

### The full stack with Docker (PostgreSQL)

```bash
cp .env.example .env      # set POSTGRES_PASSWORD and a random JWT_SECRET (>= 32 chars)
docker compose up --build
```

Then open http://localhost:8080. The UI is served by nginx, which proxies `/api` to the backend.

### A demo for customers and administrators that can be repeated

With the API for dev running and its administrator for the demo seeded, run from the root of the repository:

```bash
python scripts/demo_api.py
# For the Docker stack:
python scripts/demo_api.py --base-url http://127.0.0.1:8080/api
```

Python 3.10 or newer and its standard library are enough. On each run, the script creates two customers and
accounts that are fresh, submits four retries in parallel of one transfer of CAD 25, checks a conflict of
payload and both legs of the ledger, verifies balances of CAD 75 and 25, and exercises freezing and unfreezing by the admin
and the boundaries of authorization for customers. It prints a result in JSON and exits without success when
an assertion fails. Use a database for the local demo that is disposable, since the script adds data on purpose.
A database that already exists needs the administrator for the demo, or you provide `--admin-email` and
`--admin-password`. CI runs this same script against a database in PostgreSQL that is fresh.

---

## Configuration

Everything that depends on the environment or is secret is read by the `prod` profile from environment
variables, and it refuses to start if they are missing.

| Description | Variable |
|----------|----------|
| `dev`, which is the default, or `prod` | `SPRING_PROFILES_ACTIVE` |
| The JDBC URL, for example `jdbc:postgresql://db:5432/dbbank` | `DATABASE_URL` |
| Credentials for the database | `DATABASE_USERNAME` / `DATABASE_PASSWORD` |
| Key for signing with HMAC, 32 bytes or more | `JWT_SECRET` |
| Browser origins that may call the API, separated by commas | `CORS_ALLOWED_ORIGINS` |
| Whether to seed demo data into a database that is empty (`false` by default in prod) | `DEMO_DATA_ENABLED` |
| Makes Swagger UI plus `/v3/api-docs` reachable under prod; off unless set | `SWAGGER_UI_ENABLED` |

Settings of the product are in `application.properties` under `app.banking.*`: the limit on withdrawals each day
(5,000.00 by default), the rate for savings (2.50% each year, paid every month) and the maximum number of accounts that are open
for each customer (10).

---

## API

For the reference that is complete, see [docs/API.md](docs/API.md): endpoints, payloads, rules of the business
and codes of errors. The same information is shown interactively by Swagger UI.

A quick example:

```bash
TOKEN=$(curl -s -X POST localhost:8081/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"alex@example.com","password":"Password123!"}' | jq -r .accessToken)

curl -s localhost:8081/api/accounts -H "Authorization: Bearer $TOKEN" | jq
```

---

## Testing

```bash
cd backend/account-serv && ./mvnw verify          # unit, API and concurrency tests
cd frontend/eq-banking-web && npx ng test --watch=false
```

Rules of the domain, authentication and lockout, boundaries of authorization between
customers, validation, limits each day, rules for transfers, replay that is idempotent, output in CSV, calculation of
interest across boundaries of months, and concurrency are covered by the tests of the backend. The tests of concurrency fire
withdrawals in parallel and transfers in opposite directions, and assert that no account becomes overdrawn and that no money gets
created or lost.

For quick checks locally, the suite of the backend uses H2 by default. The mode of compatibility with PostgreSQL in H2
does not establish how locking behaves in PostgreSQL. H2 is set explicitly to 2.5.250 in order to fix the
[regression of CHECK across connections](https://github.com/h2database/h2database/issues/4308)
in 2.4.240, as listed in the [release notes upstream](https://github.com/h2database/h2database/releases/tag/version-2.5.250).
To exercise that behaviour, the fixtures for upgrades keep connections of JDBC that are separate.
To run the whole suite together with the
regressions of the API that run only on PostgreSQL, create a test database that is dedicated and empty, and supply the settings for its connection:

```bash
cd backend/account-serv
export SPRING_DATASOURCE_URL=jdbc:postgresql://127.0.0.1:5432/banking_test
export SPRING_DATASOURCE_USERNAME=bank_test
export SPRING_DATASOURCE_PASSWORD=bank_test
export BANKING_POSTGRES_TESTS=true
./mvnw verify
```

On H2, the regressions for PostgreSQL refuse to run. They hold a lock on an account until
`pg_stat_activity` confirms that every request to the API in parallel is waiting on a lock of a row in the database,
and then they verify replay with the same key, payloads that conflict, transfers that are keyed in opposite directions, rollback
after a rejection, exactly two legs of the ledger for each transfer, and the balance of the ledger as it runs for each
account. Fixtures for upgrades migrate data from V1 that is actual, preserve receipts and keys from legacy that are valid,
and reject references that are ambiguous before changing rows of the ledger or widths of columns. They run on
H2 and in the jobs for PostgreSQL. CI runs these checks and the demo of the API on PostgreSQL 16 and 17
(17 is used by the stack in Docker), and the job for the frontend covers the behaviour of retries and receipts for customers and
the states of success and failure of actions by an administrator.

---

## Notes on design

- **The ledger comes first.** The only path in the code that changes a balance is `LedgerService`, and it requires
  a transaction that already exists (`Propagation.MANDATORY`), so an update of a balance is never persisted
  without the entry in the ledger that belongs to it.
- **Locking.** When money moves, rows of accounts are locked. For transfers, the two accounts are locked in ascending
  order of id, and the query for locking does not lock their owners as well. Columns with `@Version` add checks that are
  optimistic on top. Transfers that are keyed first lock the row of the user who calls, so other transfers that are keyed by
  that caller wait before the key is checked. This works across instances of the API that share one database.
- **Idempotency.** A transfer that is submitted with an `Idempotency-Key` is stored together with a hash of its
  payload, inside the same transaction that writes both legs of the ledger. A retry returns the original reference of the
  transfer and its details, with the current view of `fromAccount`. Reusing a key with a payload that is
  different returns `409`. Transactions of transfers use `READ_COMMITTED` explicitly, so a lookup of a key
  after waiting sees the commit that came before. Transfers that fail roll back the key and all movement of
  money, and a retry later that is funded can succeed.
- **References and upgrades.** References of the ledger that are new keep the UUID that is random and complete.
  Legs that duplicate `(reference, type)` are rejected by the database, and replay only reads a receipt that is outgoing
  and owned by the caller. Columns of references are widened by V2 without rewriting V1 or receipts that are old.
  Its preflight allows one leg of deposit, withdrawal or interest, or one pair of outgoing and incoming
  with the same amount and currency on accounts that are different. References that are old and ambiguous or unpaired
  stop startup, and the reference that conflicts is reported;
  reconcile the history that exists explicitly before trying again. The migration never deletes or
  renumbers rows of the ledger. Before applying upgrades of the schema, stop every instance of the app that writes
  money, including versions that are old.
- **Time.** All time of the business is UTC and comes from a `Clock` that can be injected, which keeps limits
  each day and runs of interest testable.
- **Errors.** Exceptions of the domain map to 404, 409, 422 and 423, and every body of an error is a problem
  document of RFC 7807, with `errors` at the level of fields for failures of validation.

---

## Scope and limits

This is a simulation of banking for a portfolio, with authorization for customers and admins and movement of
money that is transactional. Deposits and funding at the start are simulated, and there is no settlement with the outside or
integration with banks. Transfers have legs of debit and credit that are balanced, but this is not a general
ledger that is complete. Fields of the ledger are append-only through the application, and they are not protected from changes
made directly by an administrator of the database.

Idempotency applies only to transfers, requires a header, is scoped to the user who is authenticated,
and keeps keys that succeeded without expiry. The scale of amounts is normalized (`40` and `40.00` replay
the same transfer), while the text of the description stays part of the hash of the payload. Keys that are different for one
user are serialized on purpose, as a tradeoff that is simple for correctness. The UI keeps the key of an attempt
during retries on the screen for review, and a reload or an attempt that is edited anew creates a key that is new.
The tests demonstrate behaviour under concurrency that is bounded, on one database, not failover, capacity under load,
or a review of security or compliance for production.

---

## Author

**Dadabee**  
Student of Computer Science, B.Sc.  
Aspiring Software Engineer

GitHub: https://github.com/Dadabeee

## License

Provided for educational and portfolio purposes.
