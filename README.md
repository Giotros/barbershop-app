![Barbershop App](assets/banner.svg)

# Barbershop App

A booking app for barbershops: appointments, scheduling and the admin side a
small shop actually needs, without enterprise software overhead.

![Architecture](assets/architecture.svg)

## Stack

Node.js server (`server.js`, `auth.js`, `database.js`), email and SMS
modules, a scheduler, Docker and Railway config in the repo.

## Run it

Copy `.env.example` to `.env`, set your own JWT secret and admin password,
then run the server or the Docker setup. Keep real values only in your local
`.env`, never in a commit.

## Day to day

[RUNBOOK.md](RUNBOOK.md) covers the boring parts that matter once a shop
depends on this: checking the service, backups, rotating credentials and
what to look at first when bookings stop arriving.

## Honest limits

Built for a single shop flow first. Multi-branch, payments and staff
permissions are the obvious next steps, not hidden features.

## Next idea

No-show reduction: automatic reminder timing based on each client's history,
plus a waitlist that fills cancelled slots by SMS. That is the feature a
shop owner feels in revenue, not in screenshots.
