# Barbershop App

A booking app for barbershops: appointments, scheduling and the admin side a
small shop actually needs, without enterprise software overhead.

## Stack
Node.js server (server.js, auth.js, database.js), email and SMS modules, a
scheduler, Docker and Railway config in the repo.

## Run it
Copy `.env.example` to `.env`, set your own JWT secret and admin password,
then run the server or the Docker setup.


## Honest limits
Built for a single shop flow first. Multi-branch, payments and staff
permissions are the obvious next steps, not hidden features.

## Next idea
No-show reduction: automatic reminder timing based on each client's history,
plus a waitlist that fills cancelled slots by SMS. That is the feature a shop
owner feels in revenue, not in screenshots.
