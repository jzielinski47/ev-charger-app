# EV Charger Map - Backend

**Author:** Jakub Zieliński

EV Charger Map is being developed as a Bachelor of Engineering Thesis for the Applied Computer Science program at Cracow University of Technology.

This repository contains the backend service of the application. It lets users find EV charging stations within a radius of a chosen point or inside the visible map area, and narrow the results down to stations whose connectors fit the selected vehicle. It also manages user accounts and their personal vehicles. The project is still under heavy development so many changes may occur between versions. Expect updates.

**AI contribution:** Claude Code was used under the author's supervision to generate repetitive parts of the code, unit tests and this README.

## Table of Contents

- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Architecture](#architecture)
- [Testing](#testing)
- [API Documentation](#api-documentation)
- [Copyright & Licensing](#copyright--licensing)

## Key Features
- **Secure Access & Roles:** Implemented JWT authentication with Role-Based Access Control (RBAC) to ensure data privacy and secure admin-only endpoints.
- **Proximity Search:** Built spatial queries (via PostGIS and Hibernate-Spatial) leveraging database spatial indexing to help users instantly find nearby EV charging stations.
- **Personalized Garage Management:** Developed CRUD operations allowing users to easily add, manage, and set an active vehicle.
- **Hybrid API Architecture:** Utilized GraphQL for flexible, high-performance charger data retrieval, alongside REST APIs for authentication and vehicle management.
- **Rate Limiting:** In-memory per-client limits (Bucket4j + Caffeine) protect the server from request floods: anonymous clients get 5 requests per minute (keyed by IP), authenticated users 20 per minute (keyed by account), admins, `/api/auth/**` and the API docs are exempt. Exceeding the limit returns `429` with a `Retry-After` header. Limits are configurable via the `rate-limit.*` properties in `application.properties`.
- **Scheduled Replication (ChargerSync):** A background job syncs Open Charge Map data into the local database every three hours. The area is configurable through the `charger.sync.*` properties (by default 50 km around `50.0339, 19.5842`, up to 500 stations). Client queries are served from the local database only, so they do not depend on third-party latency or external rate limits.
- **Car Catalogue:** A public list of EV brands and popular models with preset inlets, battery and charging power, used to fill in the vehicle form faster.

## Technology Stack

- **Core:** Java 21 LTS (Amazon Corretto, virtual threads enabled), Spring Boot 4.1
- **Build Tool:** Gradle (Kotlin DSL)
- **Database:** PostgreSQL 16 with PostGIS 3.5 (`postgis/postgis:16-3.5-alpine`), schema versioned with Flyway
- **Spatial:** Hibernate Spatial, JTS geometry types, GiST spatial index
- **API:** REST (Spring WebMVC), GraphQL (Spring for GraphQL), OpenAPI / Swagger UI (springdoc)
- **Security:** Spring Security, JWT (jjwt) access tokens, rotating refresh tokens
- **Rate Limiting:** Bucket4j, Caffeine
- **Mapping & Boilerplate:** MapStruct, Lombok
- **Data Access:** Spring Data JPA
- **Monitoring:** Spring Boot Actuator (health endpoint)
- **Infrastructure:** Docker & Docker Compose
- **Testing:** JUnit 5, Mockito, Testcontainers, GitHub Actions CI pipeline

## Getting Started

To run the application locally, you need to configure the environment and start the required database services.

### 1. Environment Configuration
Create a `.env` file in the root directory of the project (you can copy `.env.sample`) and populate it with the required values:

```dotenv
DB_NAME=evcm
DB_USER=your_postgres_user
DB_PASSWORD=your_postgres_user_password
DB_PORT=5432

OPEN_CHARGE_API_KEY=open_charge_api_generated_key

JWT_SECRET_KEY=jwt_secret_key
JWT_EXP_TIME=3600000
BACKEND_PORT=8080
```

`ADMIN_EMAIL` and `ADMIN_PASSWORD` are optional. On startup the server creates an admin account (roles `USER` and `ADMIN`) if it does not exist yet, by default `admin@localhost` / `admin`. Change these values outside local development.

### 2. Running the Application
Once the `.env` file is ready, Docker Compose starts the whole backend: the server container (`backend-server`) and the PostgreSQL + PostGIS database (`evcm_postgis`). The server waits until the database passes its health check. The backend service is defined under the `dev` profile:

```bash
docker compose --profile dev up -d
```

To run the server from the IDE or with `./gradlew bootRun` instead, start only the database with `docker compose up -d`. Flyway creates the schema on the first start, and the first charger sync runs one hour after startup (admins can trigger an import earlier, see [Admin](#admin--apiadminchargers)).

### 3. Running Tests
To execute the test suite run the following command (Docker must be running, see [Testing](#testing)):

```bash
./gradlew test
```

## Architecture
<img width="1714" height="952" alt="evcm" src="https://github.com/user-attachments/assets/47e18fcd-90cc-457c-82d1-be267c4156e4" />

### System Overview

The system follows a client-server architecture with a thin client. The web client (React, served locally on `http://localhost:5173`) is only the presentation layer, while business logic, access control and data matching live on the server. Changes to the business rules therefore only need a server release.

The server is a single Spring Boot application that exposes:

- a **REST API** for authentication, user accounts, vehicles, the car catalogue and admin tooling,
- a **GraphQL API** for charger search, so the client asks only for the station fields it actually displays.

Charger data comes from [Open Charge Map](https://openchargemap.org) and is replicated into PostgreSQL with PostGIS. Only the server talks to Open Charge Map, so client traffic never counts against its rate limits.

### Layers and Packages

The server uses a three-layer architecture (controller, service, repository) built on Spring's `@Controller` / `@Service` / `@Repository` stereotypes and constructor-based dependency injection. Packages are split by layer rather than by domain:

| Package | Responsibility |
|---|---|
| `controller.app` | REST controllers used by the client (`AuthController`, `UserController`, `VehicleController`, `CatalogController`) and the GraphQL `ChargePointController` |
| `controller.integration` | `OpenChargeController`: admin-only access to Open Charge Map |
| `service` | Business logic: `AuthService`, `SessionService`, `UserService`, `VehicleService`, `CatalogService`, `LocalChargePointService`, `OpenChargeApiService` |
| `repository` | Spring Data JPA repositories and the native spatial search (`ChargerPointSearchRepositoryImpl`) |
| `entity` | JPA entities and enums (`UserRole`, `VehicleInlet`, `ConnectorType`, `CurrentType`, ...) |
| `dto` | Request objects (`req.local` from the client, `req.ocm` mirroring Open Charge Map JSON) and response objects (`res`) |
| `mapper` | MapStruct `ChargerMapper` from Open Charge Map DTOs to entities |
| `security` | `JwtService`, `JwtAuthFilter`, `RateLimitFilter` |
| `scheduler` | `ChargerSyncScheduler` |
| `exception` | Domain exceptions, `GlobalExceptionHandler` (REST) and `GraphQlErrorHandler` (GraphQL) |
| `config` | Security, CORS, OpenAPI, scheduling and typed `@ConfigurationProperties` |

Controllers are thin: they validate input (`@Valid` with Jakarta Bean Validation) and delegate to a service. Services do not deal with HTTP status codes; they throw domain exceptions such as `InvalidFieldException` or `LastAdminException`, which the exception handlers turn into the error formats described in [API Documentation](#api-documentation). Most services run in read-only transactions by default and mark writing methods explicitly.

The Open Charge Map client is hidden behind the `OpenChargeApiContract` interface, so another charger data provider can be plugged in without changing the code that uses it.

### Request Flow

```
client ──► JwtAuthFilter ──► RateLimitFilter ──► controller ──► service ──► repository ──► PostgreSQL + PostGIS
```

1. `JwtAuthFilter` reads the `Authorization: Bearer` header, validates the token and puts the user into the security context.
2. `RateLimitFilter` takes a token from the client's bucket (keyed by account or IP) or answers `429`.
3. Spring Security checks the route rules (public, authenticated, `ADMIN`).
4. The controller maps the request to a DTO and calls the service, which works with entities through repositories and returns response DTOs.

### Data Model

Entities and DTOs are kept apart, so the database structure is never exposed directly and sensitive fields (such as the password hash) never leave the server.

- **User** (`users` table, since `user` is reserved in PostgreSQL) implements Spring Security's `UserDetails` and holds a set of roles (`USER`, `ADMIN`) and an optional avatar seed.
- **Vehicle** belongs to one user and stores brand, model, year, market, battery and charging parameters. Supported inlets are stored as strings in the `vehicle_inlets` table.
- **ChargerPoint** with **AddressInfo** (location), **Connection** (connector type, current type, power), **Operator** and **DataProvider** mirrors the relevant part of the Open Charge Map model.
- **RefreshToken** stores hashed refresh tokens per user.
- **CarBrand** and **CarModel** form the car catalogue.

The schema is created and versioned by Flyway migrations in `src/main/resources/db/migration` (`V1` to `V8`). Hibernate runs with `ddl-auto=validate`, so it only checks that entities match the migrated schema.

### Charger Data Sync

1. `OpenChargeApiService` calls the Open Charge Map API with a centre point, distance and result limit, and reads the response into `ChargerPointRequest` records.
2. `ChargerMapper` (MapStruct) converts them into entities and builds the station location as a JTS `Point` in SRID 4326 (WGS 84, the system used by GPS and Open Charge Map).
3. Stations are upserted: new ones are inserted and existing ones are updated, so repeated imports never create duplicates. The result reports how many stations were created and updated.

The import is started either by `ChargerSyncScheduler` (every three hours, configured with `charger.sync.*`, can be switched off with `charger.sync.enabled=false`) or manually by an admin through `/api/admin/chargers/save`.

### Spatial Search

Station locations are stored in `address_info.location` as `geometry(Point, 4326)` with a GiST index (migration `V2`). `ChargerPointSearchRepositoryImpl` builds a native SQL query, since JPQL has no PostGIS functions:

- **Radius search:** `ST_DWithin` uses the GiST index to discard far-away stations (the radius is converted from kilometres to degrees), then `ST_DistanceSphere` computes the exact distance in metres and filters out stations outside the radius.
- **Viewport search:** the `&&` operator checks the station against a box built with `ST_MakeEnvelope`; distance is measured from the centre of the box.
- **Connector matching:** a `CROSS JOIN LATERAL` subquery counts, for each station, the connections that match the vehicle's compatible connector types and the requested current, and finds their highest power. Stations without a matching connection are dropped. The inlet-to-connector mapping is defined in the `VehicleInlet` enum (see [Vehicles](#vehicles--apivehicles)).
- **Sorting and paging** run in the database. Sorting by power or number of points always falls back to distance and station id, so the order is deterministic.

The search returns only station ids and distances. The full stations are then loaded in one query (`findAllWithDetailsByIdIn`, `JOIN FETCH` on address, operator and data provider), which avoids N+1 queries. All values are bound as query parameters.

### Security

- **Stateless sessions:** the server keeps no HTTP session; every request carries its own token. CSRF protection is disabled because tokens are sent in the `Authorization` header, not in cookies.
- **Login:** `AuthService` passes the credentials to Spring Security's `AuthenticationManager`, which uses a `DaoAuthenticationProvider` with BCrypt password hashes.
- **Access tokens:** JWTs signed with HMAC (`JWT_SECRET_KEY`). `JwtAuthFilter` validates the signature and expiry only and reads the e-mail and roles from the token, so no database lookup is needed per request.
- **Refresh tokens:** 32 random bytes from `SecureRandom`, Base64URL-encoded. Only their SHA-256 hash is stored, together with the expiry date (30 days by default). Each refresh token works once and is replaced by a new pair; changing the password revokes all of a user's refresh tokens.
- **Roles:** `USER` for every new account, `ADMIN` for `/api/admin/**` and access to all vehicles. The last admin account cannot be deleted.
- **CORS:** allows the local client origin, the `GET`, `POST`, `PUT` and `DELETE` methods and the `Authorization` and `Content-Type` headers, and exposes the rate limit headers (`Retry-After`, `X-Rate-Limit-Remaining`).

## Testing

The test suite runs with JUnit 5 and is split into packages that mirror the main source tree:

- **Unit tests** cover services, filters, enums and DTO validation. Dependencies are replaced with Mockito mocks and every test follows the Arrange-Act-Assert pattern.
- **Integration tests** run against a real `postgis/postgis:16-3.5-alpine` container started by Testcontainers (`TestContainersConfig`). An in-memory database such as H2 cannot run PostGIS functions, so the spatial queries, repositories and Flyway migrations are tested on the same image as production.
- **Controller tests** cover the REST and GraphQL endpoints together with security rules, validation and error responses, rate limiting and the health endpoint.

Docker must be running for `./gradlew test`. The [CI workflow](.github/workflows/ci.yaml) runs the full suite on GitHub Actions for every pull request. The [Postman collection](postman) covers end-to-end scenarios for auth, users, vehicles, chargers and rate limiting.

## API Documentation

The server exposes a REST API for authentication, vehicle management and admin tooling, and a GraphQL API for charger search. With the app running locally (default port `8080`):

| Resource | URL |
|---|---|
| Swagger UI (REST) | `http://localhost:8080/swagger-ui/index.html` |
| OpenAPI spec | `http://localhost:8080/v3/api-docs` (`/v3/api-docs.yaml` for YAML) |
| GraphQL endpoint | `POST http://localhost:8080/graphql/chargers` |
| GraphiQL playground | `http://localhost:8080/graphiql?path=/graphql/chargers` |
| Health check | `GET http://localhost:8080/actuator/health` |

A ready-to-use Postman collection is available in [`postman/`](postman).

### Authentication

Protected endpoints require a JWT obtained from `POST /api/auth/login`, sent as:

```
Authorization: Bearer <token>
```

Login also returns a `refreshToken` (valid 30 days, configurable via `security.jwt.refresh-expiration`). When the access token expires, exchange the refresh token at `POST /api/auth/refresh` for a new pair; every refresh token can be used only once. `POST /api/auth/logout` revokes it. Access tokens are stateless and stay valid until they expire.

A missing, invalid or expired token on a protected endpoint returns `401`; a valid token without the required role returns `403`:

```json
{ "error": "Unauthorized", "message": "Authentication required" }
```

| Access level | Endpoints |
|---|---|
| Public | `/api/auth/**`, `/api/catalog/**`, `/graphql/chargers`, `/actuator/health`, Swagger / OpenAPI docs |
| Authenticated (`USER` or `ADMIN`) | `/api/users/me/**`, `/api/vehicles/**` |
| Admin only (`ADMIN`) | `/api/admin/**` |

### Rate Limiting

All endpoints except `/api/auth/**`, `/api/catalog/**`, `/actuator/health` and the API docs are rate limited per client. Admins are never limited.

| Client | Key | Default limit |
|---|---|---|
| Anonymous | IP address | 5 requests / minute |
| Authenticated | account | 20 requests / minute |

Every limited response carries an `X-Rate-Limit-Remaining` header. Exceeding the limit returns:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 42

{ "error": "Too Many Requests", "message": "Rate limit exceeded, retry in 42 seconds" }
```

### Validation Errors

A `400` caused by an invalid request body lists every failing field:

```json
{
  "error": "Bad Request",
  "message": "Validation failed",
  "errors": [
    { "field": "email", "message": "Please provide a valid email address" },
    { "field": "password", "message": "Password must be at least 8 characters long" }
  ]
}
```

A value of the wrong type (for example an unknown enum value) is reported as `{ "field": "<path>", "message": "Invalid value" }`. A body that is not valid JSON returns `{ "error": "Bad Request", "message": "Malformed request body" }` without `errors`.

### REST Endpoints

#### Auth — `/api/auth`

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/auth/signup` | Public | Register a new user account |
| `POST` | `/api/auth/login` | Public | Log in and receive an access and refresh token |
| `POST` | `/api/auth/refresh` | Public | Exchange a refresh token for a new pair |
| `POST` | `/api/auth/logout` | Public | Revoke a refresh token |

**`POST /api/auth/signup`**

```json
{
  "name": "Jan",
  "surname": "Kowalski",
  "email": "jan@example.com",
  "password": "secret123"
}
```

| Field | Rules |
|---|---|
| `name`, `surname` | required, max 255 chars |
| `email` | required, valid email, max 100 chars |
| `password` | required, 8–255 chars |

Response `200 OK`:

```json
{ "id": 1, "name": "Jan", "surname": "Kowalski", "email": "jan@example.com", "roles": ["USER"] }
```

Errors: `400` validation failed, `409` email already registered.

**`POST /api/auth/login`**

```json
{ "email": "jan@example.com", "password": "secret123" }
```

Response `200 OK` (`expiresIn` and `refreshExpiresIn` in milliseconds):

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "expiresIn": 3600000,
  "refreshToken": "q3Jx0b0...",
  "refreshExpiresIn": 2592000000
}
```

Errors: `400` validation failed, `401` bad credentials.

**`POST /api/auth/refresh`**

```json
{ "refreshToken": "q3Jx0b0..." }
```

Response `200 OK` with the same body as login. The submitted refresh token is revoked. Errors: `400` validation failed, `401` refresh token unknown, already used, revoked or expired.

**`POST /api/auth/logout`**

Same body as refresh. Response `204 No Content`, also when the token was already revoked. Errors: `400` validation failed.

#### Current user — `/api/users/me`

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/users/me` | Profile of the logged-in user |
| `PUT` | `/api/users/me` | Change name and surname |
| `PUT` | `/api/users/me/password` | Change password |
| `PUT` | `/api/users/me/avatar` | Set or clear the DiceBear avatar seed |
| `DELETE` | `/api/users/me` | Delete the account |

`GET`, `PUT /api/users/me` and `PUT /api/users/me/avatar` return the profile:

```json
{ "id": 1, "name": "Jan", "surname": "Kowalski", "email": "jan@example.com", "roles": ["USER"], "avatarSeed": "Felix-42" }
```

**`PUT /api/users/me`**: `{ "name": "Jan", "surname": "Kowalski" }`, both required, max 255 chars. The e-mail cannot be changed.

**`PUT /api/users/me/password`**: `{ "currentPassword": "secret123", "newPassword": "newSecret456" }`, `newPassword` 8–255 chars. Revokes every refresh token of the user (other devices are logged out at their next refresh) and returns a new token pair with the same body as login. A wrong `currentPassword` returns `400` with a field error on `currentPassword`.

**`PUT /api/users/me/avatar`**: `{ "seed": "Felix-42" }`. The frontend renders the avatar with DiceBear from this seed; the backend only stores it. The seed is 1–64 characters of letters, digits, `-` or `_`; `null` (or `{}`) clears it and the frontend falls back to initials. Do not derive the seed from personal data such as the e-mail, since it is sent to the DiceBear API.

**`DELETE /api/users/me`**: `{ "password": "secret123" }`. Returns `204 No Content` and permanently deletes the user, their vehicles and refresh tokens. A wrong password returns `400` with a field error on `password`; deleting the last admin returns `409`.

Errors on all endpoints: `400` validation failed, `401` missing, invalid or expired token.

#### Vehicles — `/api/vehicles`

All vehicle endpoints require authentication. Regular users can only see and modify their own vehicles; admins can access every vehicle.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/vehicles` | List vehicles |
| `GET` | `/api/vehicles/{vehicleId}` | Get a single vehicle |
| `POST` | `/api/vehicles` | Add a vehicle |
| `PUT` | `/api/vehicles/{vehicleId}` | Replace a vehicle's data |
| `DELETE` | `/api/vehicles/{vehicleId}` | Delete a vehicle |

Optional query parameter `targetEmail` on `GET /api/vehicles` and `POST /api/vehicles`:

- **Admin:** `GET` returns the vehicles of that user (all vehicles when omitted); `POST` creates the vehicle on that user's behalf.
- **User:** ignored on `POST`; on `GET` any email other than your own returns `403`.

**Request body** (`POST` and `PUT`):

```json
{
  "brand": "Tesla",
  "model": "Model 3",
  "yearOfProduction": 2023,
  "supportedInlets": ["CCS2", "TYPE_2"],
  "vehicleOriginatingMarket": "EUROPE",
  "batteryCapacityKwh": 75.0,
  "maxAcPowerKw": 11.0,
  "maxDcPowerKw": 250.0,
  "acPhases": 3
}
```

| Field | Type | Rules |
|---|---|---|
| `brand`, `model` | string | optional |
| `yearOfProduction` | integer (year) | optional |
| `supportedInlets` | array of `VehicleInlet` | **required**, non-empty |
| `vehicleOriginatingMarket` | `EUROPE` \| `NORTH_AMERICA` \| `CHINA` \| `JAPAN` \| `OTHER` | optional |
| `batteryCapacityKwh`, `maxAcPowerKw`, `maxDcPowerKw` | number | optional, > 0 |
| `acPhases` | integer | optional, 1–3 |

`PUT` replaces every field, so omitted fields are cleared.

**Response** (single object, or an array for `GET /api/vehicles`):

```json
{
  "id": 7,
  "brand": "Tesla",
  "model": "Model 3",
  "yearOfProduction": 2023,
  "supportedInlets": ["CCS2", "TYPE_2"],
  "vehicleOriginatingMarket": "EUROPE",
  "batteryCapacityKwh": 75.0,
  "maxAcPowerKw": 11.0,
  "maxDcPowerKw": 250.0,
  "acPhases": 3,
  "ownerId": 1
}
```

`DELETE` returns `200 OK` with an empty body.

Errors: `400` validation failed, `401` missing, invalid or expired token, `403` `targetEmail` used by a non-admin, `404` vehicle does not exist or belongs to another user.

**Vehicle inlets** and the charger connectors they are compatible with (used by the GraphQL `vehicleId` filter):

| `VehicleInlet` | Compatible connector types |
|---|---|
| `TYPE_1` | `TYPE_1` |
| `CCS1` | `CCS1`, `TYPE_1` |
| `TYPE_2` | `TYPE_2`, `TYPE_2_SOCKET_ONLY`, `TYPE_2_TETHERED` |
| `CCS2` | `CCS2`, `TYPE_2`, `TYPE_2_SOCKET_ONLY`, `TYPE_2_TETHERED` |
| `CHADEMO` | `CHADEMO` |
| `NACS` | `NACS`, `TESLA` |

#### Catalogue — `/api/catalog`

Public and not rate limited. Used to prefill the vehicle form; brand and model in a vehicle remain free text.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/catalog/brands` | List brands |
| `GET` | `/api/catalog/brands/{slug}/models` | List models of a brand |

```json
[{ "slug": "tesla", "name": "Tesla" }]
```

```json
[
  {
    "id": 2,
    "name": "Model 3 Long Range",
    "supportedInlets": ["CCS2"],
    "batteryCapacityKwh": 75.0,
    "maxAcPowerKw": 11.0,
    "maxDcPowerKw": 250.0,
    "acPhases": 3
  }
]
```

#### Admin — `/api/admin/chargers`

Admin-only tools for working directly with [Open Charge Map](https://openchargemap.org). Regular charger data is replicated automatically by the scheduled ChargerSync job.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/admin/chargers?latitude={lat}&longitude={lon}&distance={km}&maxResults={n}` | Preview raw OCM chargers around a point; nothing is saved. `maxResults` defaults to 100 |
| `POST` | `/api/admin/chargers/save?latitude={lat}&longitude={lon}&distance={km}&maxResults={n}` | Fetch OCM chargers around a point and save them to the local database. `maxResults` defaults to 1000 |

Both return the raw OCM charger list. Errors: `401` when not logged in, `403` when not an admin, `500` when OCM returns no data.

### GraphQL API

Endpoint: `POST /graphql/chargers`. Public, but the `vehicleId` filter requires a Bearer token.

#### Schema

```graphql
type Query {
    chargerPointById(id: ID!): ChargerPoint
    allChargerPointsInProximity(lat: Float!, lon: Float!, proximity: Float!, vehicleId: ID,
                                filter: ChargerFilter, sort: ChargerSort = DISTANCE,
                                limit: Int = 100, offset: Int = 0): [ChargerPoint!]!
    allChargerPointsInBounds(north: Float!, south: Float!, east: Float!, west: Float!, vehicleId: ID,
                             filter: ChargerFilter, sort: ChargerSort = DISTANCE,
                             limit: Int = 100, offset: Int = 0): [ChargerPoint!]!
}

input ChargerFilter {
    currentType: CurrentKind
    operationalOnly: Boolean
}

enum CurrentKind {
    AC
    DC
}

enum ChargerSort {
    DISTANCE
    POWER
    POINTS
}

type ChargerPoint {
    id: ID!
    addressInfo: AddressInfo!
    connections: [Connection!]!
    operator: Operator
    dataProvider: DataProvider
    isOperational: Boolean
    usageCost: String
    numberOfPoints: Int
    dateLastVerified: String
    dateLastConfirmed: String
    distanceKm: Float
}

type DataProvider {
    id: ID!
    license: String
}

type Operator {
    id: ID!
    name: String
    websiteUrl: String
    phone: String
    email: String
    faultReportEmail: String
}

type AddressInfo {
    id: ID!
    title: String
    addressLine1: String
    town: String
    latitude: Float
    longitude: Float
    accessComments: String
}

type Connection {
    id: ID!
    amps: Int
    voltage: Int
    powerKW: Float
    quantity: Int
    connectorType: String
    currentType: String
}
```

#### Queries

**`chargerPointById(id)`** — a single charger. Returns a `NOT_FOUND` error when the id does not exist.

**`allChargerPointsInProximity(lat, lon, proximity, ...)`** — chargers within `proximity` **kilometres** of the given WGS84 coordinates. `distanceKm` is measured from `lat`/`lon`.

**`allChargerPointsInBounds(north, south, east, west, ...)`** — chargers inside a map viewport. `distanceKm` and the `DISTANCE` sort use the centre of the box. Boxes crossing the antimeridian (`west > east`) are rejected; split them into two queries.

Both searches share these arguments:

- `vehicleId` — only chargers with at least one connector compatible with that vehicle's inlets (see the inlet table above). Requires authentication (`UNAUTHORIZED` otherwise) and must belong to the caller (`NOT_FOUND` otherwise).
- `filter.currentType` — `AC` (single- or three-phase) or `DC`; keeps chargers with at least one connection of that current. Combined with `vehicleId`, the same connection must match both.
- `filter.operationalOnly` — `true` keeps only chargers whose `isOperational` is `true` (unknown status is excluded).
- `sort` — `DISTANCE` (nearest first, default), `POWER` (strongest connection first; with `vehicleId` or `currentType` only matching connections count) or `POINTS` (most `numberOfPoints` first). Unknown values go last; ties are broken by distance.
- `limit` (1–500, default 100) and `offset` (default 0) page through the sorted results.

Invalid arguments (coordinates out of range, `proximity <= 0`, `south > north`, `west > east`, `limit` or `offset` out of range) return a `BAD_REQUEST` error. `distanceKm` is `null` in `chargerPointById`.

#### Field values

- `connectorType`: `TYPE_1`, `TYPE_2`, `TYPE_2_SOCKET_ONLY`, `TYPE_2_TETHERED`, `CCS1`, `CCS2`, `CHADEMO`, `TESLA`, `NACS`, `UNKNOWN`
- `currentType`: `AC_1P`, `AC_3P`, `DC`, `UNKNOWN`
- `dateLastVerified`, `dateLastConfirmed`: ISO-8601 UTC timestamps, e.g. `2025-03-14T09:26:53Z`

#### Example

```graphql
query {
  allChargerPointsInProximity(lat: 50.0647, lon: 19.9450, proximity: 5, vehicleId: 7,
                              filter: { currentType: DC, operationalOnly: true },
                              sort: POWER, limit: 50, offset: 0) {
    id
    distanceKm
    isOperational
    addressInfo { title addressLine1 town latitude longitude }
    operator { name websiteUrl }
    connections { connectorType currentType powerKW quantity }
  }
}
```

```bash
curl -X POST http://localhost:8080/graphql/chargers \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"query":"{ allChargerPointsInProximity(lat: 50.0647, lon: 19.9450, proximity: 5, vehicleId: 7) { id addressInfo { title town } connections { connectorType powerKW } } }"}'
```

## Copyright & Licensing
Copyright (c) 2026 Jakub Zieliński. All Rights Reserved.

This repository and its source code are published for portfolio demonstration and professional evaluation.

You are granted permission to download, review, and run the code locally strictly for personal, non-commercial purposes.

However, this remains a proprietary application. You may not use, distribute, deploy, or modify this code (in whole or in part) for any commercial purpose or financial gain without my explicit written permission.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE..
