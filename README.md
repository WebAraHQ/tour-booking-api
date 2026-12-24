# Tour Booking API

A REST API for travel agencies: tours, upcoming departures, live seat availability and bookings with cancellation.

Built with **Node.js** and the built-in `node:http` module — **zero runtime dependencies** — and tested with the native `node:test` runner.

![tests](https://github.com/WebAraHQ/tour-booking-api/actions/workflows/tests.yml/badge.svg)

## Features

- Tour catalog with filters by category and maximum price
- Upcoming departures only, sorted by date, with `seatsLeft` and `soldOut`
- Bookings that never exceed departure capacity (`409 Conflict` when full)
- Cancellation that returns seats to the departure
- Request validation, including Iranian mobile number format
- Consistent JSON errors (`400`, `404`, `409`, `500`)
- 16 automated tests covering business rules and HTTP endpoints

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `GET` | `/api/tours?category=&maxPrice=` | List tours |
| `GET` | `/api/tours/:id` | Tour details with upcoming departures |
| `GET` | `/api/departures?date=YYYY-MM-DD` | Search upcoming departures by exact date, including seat availability |
| `POST` | `/api/bookings` | Create a booking |
| `GET` | `/api/bookings/:id` | Get a booking |
| `POST` | `/api/bookings/:id/cancel` | Cancel a booking |

## Booking and Cancellation Flow

```mermaid
flowchart TD
    A[GET /api/tours] --> B[GET /api/tours/:id]
    B --> C[Choose an upcoming departure]
    C --> D[POST /api/bookings]
    D --> E{Booking request valid?}
    E -->|No| F[Return 400 validation errors]
    E -->|Yes| G{Departure exists?}
    G -->|No| H[Return 404]
    G -->|Yes| I{Enough seats available?}
    I -->|No| J[Return 409 conflict]
    I -->|Yes| K[Create confirmed booking and reserve seats]
    K --> L[POST /api/bookings/:id/cancel]
    L --> M[Mark booking cancelled and restore seats]
```

### Create a booking

```bash
curl -X POST http://localhost:3000/api/bookings \
  -H "Content-Type: application/json" \
  -d '{"departureId": 1, "customerName": "Demo Customer", "phone": "09000000000", "travelers": 2}'
```

Example response:

```json
{
  "id": 1001,
  "tourTitle": "Northern Iran Weekend",
  "travelers": 2,
  "totalPrice": 18000000,
  "status": "confirmed"
}
```

## Search departures by date

Use an upcoming ISO date (`YYYY-MM-DD`) returned by `GET /api/tours/:id`. The endpoint returns matching departures with their tour details, price, remaining seats and sold-out status. Missing or invalid dates return `400`.

First list an upcoming departure date for a tour:

```bash
curl http://localhost:3000/api/tours/north-weekend
```

Then copy one of the returned dates into the search request:

```bash
curl "http://localhost:3000/api/departures?date=YYYY-MM-DD"
```

The [local walkthrough](docs/local-walkthrough.md) shows a full example request and response.

## Local walkthrough

Follow the [local API walkthrough](docs/local-walkthrough.md) to check health, list the seeded tours, and search for a departure.

For a concise project description ready for a portfolio, see the [portfolio introduction draft](docs/portfolio-introduction.md).

## Sample data and deployment status

The tours and departures in `src/seed.js` are fictional demo data, not live inventory or production prices. The API keeps tours, departures, and bookings in memory; it has no production database. Restarting the process reloads the sample catalog and removes demo bookings.

- Deployment status: not deployed.
- Release date/time: not scheduled.
- Local demo URL after starting the server: `http://localhost:3000`.
- Production deployment URL: none.

See the [hosting options and approval checklist](docs/hosting-options.md) before choosing a provider or deploying.

The booking examples below use fictional customer details and are for local demonstration only.

## Run Locally

Requires Node.js 20 or newer. The project uses only Node.js built-ins, so no `npm install` step is needed.

```bash
git clone https://github.com/WebAraHQ/tour-booking-api.git
cd tour-booking-api
npm start
```

The API listens on port `3000` by default. To choose another port, set `PORT` before starting it:

```powershell
# Windows PowerShell
$env:PORT = "3100"
npm start
```

```bash
# Linux
PORT=3100 npm start
```

Check `http://localhost:3000/health` (or the port you selected). The seeded demo catalog includes `north-weekend`, `hamedan-heritage`, `desert-camp`, and `istanbul-4d`. Departures are created relative to the server's start date (3, 7, 10, 21, and 30 days ahead); departure `3` starts fully booked. For example, inspect the Northern Iran Weekend tour and its current sample departure dates with:

```bash
curl http://localhost:3000/api/tours/north-weekend
```

Copy an upcoming departure's `date` from that response to search by exact date:

```bash
curl "http://localhost:3000/api/departures?date=YYYY-MM-DD"
```

Create a sample booking against departure `1`:

```bash
curl -X POST http://localhost:3000/api/bookings \
  -H "Content-Type: application/json" \
  -d '{"departureId":1,"customerName":"Demo Customer","phone":"09000000000","travelers":2}'
```

The API returns the booking with a generated ID and total price. Tours, departures, seat counts and bookings are held in memory: restarting the server restores the seed data and clears demo bookings. This sample setup is for local demonstration, not production persistence.

## Run with Docker

The following commands build the image, start the seeded sample API, check the container health status, and verify the HTTP health endpoint:

```bash
docker build --tag tour-booking-api:local .
docker run --detach --name tour-booking-api --publish 3000:3000 --env PORT=3000 tour-booking-api:local
docker inspect --format='{{.State.Health.Status}}' tour-booking-api
curl http://localhost:3000/health
```

Wait for Docker to report `healthy`; the initial check runs after a five-second start period. The endpoint returns `{"status":"ok"}` with HTTP 200. The image runs as the non-root `node` user, exposes container port `3000`, and checks `/health` every 30 seconds. The sample bookings are in memory and reset when the container restarts.

To stop and remove the named container after the walkthrough:

```bash
docker rm --force tour-booking-api
```

To use host port `3100`, change the publish option to `--publish 3100:3000`; keep `PORT=3000` inside the container and request `http://localhost:3100/health`. See the [deployment guide](docs/deployment.md) for the port mapping and health check details.

## Running Tests


```bash
npm test
```

## Project Structure


```
src/
  app.js         HTTP server and routing
  store.js       Tours, departures and booking rules
  validation.js  Request validation
  seed.js        Sample data
  server.js      Entry point
test/            Unit and API tests
```

## About

Developed by [WebAra](https://web-ara.com) — a software studio building web platforms, mobile apps and AI-powered products.

## License

[MIT](LICENSE) © WebAra
