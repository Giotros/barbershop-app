# Runbook

The boring parts, written down before they are urgent.

## First checks when something looks wrong

1. Is the service up, and does the booking page load?
2. Can the admin sign in? If not, check whether credentials were rotated
   recently and whether the deployment picked up the new values.
3. Are new bookings reaching the database, and are email and SMS reminders
   going out? A booking that saves but never reminds still costs a no-show.

## Backups

Back up the database on a schedule and test a restore somewhere that is not
production. A backup nobody has restored is a hope, not a backup. Keep at
least one copy away from the hosting provider.

## Credentials

The JWT secret and admin password live in environment configuration, never
in the repo. Rotate both if they were ever shared, pasted into a chat, or
committed, even briefly. Rotating the JWT secret signs everyone out, which
is the point. Tell the shop before you do it during opening hours.

## Deploying

Deploy outside peak booking hours when you can. After a deploy, make one
test booking end to end and confirm the reminder path works before calling
it done.

## Known limits

Single shop flow first. Multi-branch, payments and staff permissions are
not hidden features, so do not promise them to a shop owner yet.
