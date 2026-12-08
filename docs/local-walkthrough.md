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

Example response captured on 2026-12-08. The date changes when the sample server is started on another day:

```json
[
  {
    "departureId": 1,
    "tourId": "north-weekend",
    "tourTitle": "Northern Iran Weekend",
    "category": "domestic",
    "date": "2026-12-15",
    "price": 9000000,
    "capacity": 40,
    "bookedSeats": 0,
    "id": 1,
    "seatsLeft": 40,
    "soldOut": false
  }
]
```

The response includes the tour, date, price, capacity, booked seats, remaining seats, and sold-out status. These are sample values held in memory; restarting the server reloads the seed data.

