# Case Study Draft: Tour Booking API

> Draft for review. This document describes the sample project as it exists in the repository. It does not claim production use or customer outcomes.

## Summary

Tour Booking API is a Node.js sample service for browsing tours and departures, checking seat availability, and creating or cancelling bookings. The project demonstrates a small REST API using fictional in-memory data.

## Project context

The repository contains a tour-booking API implemented with Node.js built-in HTTP modules. The service exposes endpoints for health, tours, departure search, and booking operations. The sample catalog is seeded locally; it is not connected to a live travel inventory.

## Goal

Demonstrate the request flow for a basic tour booking API, including input validation, departure capacity checks, and cancellation.

## Implemented scope

- List tours and view tour details.
- Search upcoming departures by date and show remaining capacity.
- Create a booking when the requested seats are available.
- Cancel a booking and return its seats to the departure.
- Return JSON responses for health checks and API requests.
- Run as a local Node.js service or in the included Docker container.

## Example walkthrough

1. Start the API locally using the repository instructions.
2. Check `/health`.
3. List the seeded tours and inspect a tour's upcoming departures.
4. Search using a departure date returned by the API.
5. Create a booking with fictional sample details, then cancel it.

See `docs/local-walkthrough.md` for the repeatable commands and sample responses.

## Confirmed technical details

- Node.js 20 or newer is specified by the project.
- Runtime code uses Node.js built-in modules; no runtime package dependencies are declared.
- The API has a Dockerfile with a non-root runtime user and a health check.
- The project documents automated tests using Node.js `node:test`.
- Tour, departure, and booking data are held in memory. Restarting the process clears demo bookings.

## Current limitations

- This is a portfolio/demo project and is not deployed to production.
- It does not use a persistent database, payment service, or customer authentication.
- The sample tours, prices, and customer details are fictional.
- The API has no public production URL.

## Evidence to attach before publication

- A current screenshot or terminal capture of the local walkthrough.
- A link to the repository and its README.
- A CI or test run reference, if one is available for the publication date.

## Outcome

The repository demonstrates the documented API flow and local container setup. No business impact, user count, performance result, or production outcome is claimed in this draft.

## Before publishing

- Confirm the wording and intended audience with WebAraHQ.
- Capture current project screenshots and verify links.
- Recheck technical details against the release being presented.
- Keep the demo, fictional-data, and in-memory-storage limitations visible.
