# Local API walkthrough

This guide starts the sample API locally, checks its health, lists the seeded tours, and searches for a sample departure. It uses only the demo data shipped with the project.

## Start the server

Open a terminal in the project folder and run:

```powershell
node src/server.js
```

Keep this terminal open. The server listens on `http://localhost:3000`.

Open a second PowerShell terminal in the same folder for the requests below.

## Check the health endpoint

```powershell
Invoke-RestMethod "http://localhost:3000/health" | ConvertTo-Json -Compress
```

Example response:

```json
{"status":"ok"}
```

## List the sample tours

```powershell
$tours = Invoke-RestMethod "http://localhost:3000/api/tours"
$tours | Select-Object id, title, category, price, upcomingDepartures | Format-Table -AutoSize
```

Example output:

```json
[
  { "id": "north-weekend", "title": "Northern Iran Weekend", "category": "domestic", "price": 9000000, "upcomingDepartures": 2 },
  { "id": "hamedan-heritage", "title": "Hamedan Heritage Day Trip", "category": "domestic", "price": 2800000, "upcomingDepartures": 1 },
  { "id": "desert-camp", "title": "Desert Camp & Stargazing", "category": "nature", "price": 4500000, "upcomingDepartures": 1 },
  { "id": "istanbul-4d", "title": "Istanbul 4 Days", "category": "international", "price": 42000000, "upcomingDepartures": 1 }
]
```

The API returns each tour's category, price, and number of upcoming departures.

## Find a departure by date

Departure dates are created relative to the day the server starts. First, get the next departure date for the Northern Iran Weekend, then use that date in the search request:

```powershell
$tour = Invoke-RestMethod "http://localhost:3000/api/tours/north-weekend"
$date = $tour.departures[0].date
$departures = Invoke-RestMethod "http://localhost:3000/api/departures?date=$date"
$departures | ConvertTo-Json -Depth 4
```

The first request returns the tour and its actual upcoming departures from `src/seed.js`. The departure search uses the first date from that response, so the dates stay correct when the server starts on another day.

For example, with the sample server started on 2026-12-12, `GET /api/tours/north-weekend` returns:

```json
{
  "id": "north-weekend",
  "title": "Northern Iran Weekend",
  "category": "domestic",
  "nights": 2,
  "price": 9000000,
  "departures": [
    {
      "id": 1,
      "tourId": "north-weekend",
      "date": "2026-12-19",
      "capacity": 40,
      "bookedSeats": 0,
      "seatsLeft": 40,
      "soldOut": false
    },
    {
      "id": 2,
      "tourId": "north-weekend",
      "date": "2027-01-02",
      "capacity": 40,
      "bookedSeats": 0,
      "seatsLeft": 40,
      "soldOut": false
    }
  ]
}
```

Using the first date from that response, `GET /api/departures?date=2026-12-19` returns:

```json
[
  {
    "departureId": 1,
    "tourId": "north-weekend",
    "tourTitle": "Northern Iran Weekend",
    "category": "domestic",
    "date": "2026-12-19",
    "price": 9000000,
    "capacity": 40,
    "bookedSeats": 0,
    "id": 1,
    "seatsLeft": 40,
    "soldOut": false
  }
]
```

These example responses were captured from the API using the shipped seed data. The dates change with the server's start date; the tour, capacity, price, and availability come from `src/seed.js`. All values are fictional demo data held in memory.

## Create and cancel a seeded booking

Departure `1` is the next Northern Iran Weekend departure in the seed data. It starts with 40 available seats. Create a fictional booking for two travelers:

```powershell
curl.exe -sS -X POST "http://localhost:3000/api/bookings" `
  -H "Content-Type: application/json" `
  -d '{"departureId":1,"customerName":"Demo Customer","phone":"09000000000","travelers":2}'
```

Example response captured with the sample server started on 2026-12-13:

```json
{
  "id": 1001,
  "departureId": 1,
  "tourTitle": "Northern Iran Weekend",
  "date": "2026-12-20",
  "customerName": "Demo Customer",
  "phone": "09000000000",
  "travelers": 2,
  "totalPrice": 18000000,
  "status": "confirmed",
  "createdAt": "2026-12-13T14:41:29.004Z"
}
```

The booking ID and creation time are generated. Use the `id` returned by your request when cancelling; in this fresh demo process, the first booking ID is `1001`:

```powershell
curl.exe -sS -X POST "http://localhost:3000/api/bookings/1001/cancel"
```

The cancellation response contains the same booking with `status` changed to `cancelled`:

```json
{
  "id": 1001,
  "departureId": 1,
  "tourTitle": "Northern Iran Weekend",
  "date": "2026-12-20",
  "customerName": "Demo Customer",
  "phone": "09000000000",
  "travelers": 2,
  "totalPrice": 18000000,
  "status": "cancelled",
  "createdAt": "2026-12-13T14:41:29.004Z"
}
```

The date is based on the server start date, and `createdAt` is the actual time of the request. Cancellation returns the two seats to the departure. Restarting the server clears this in-memory demo booking.

