# The orders service

You have just joined the team that runs a small orders service: a Kotlin HTTP service with one
endpoint, `GET /orders`, which answers with the orders as a JSON array.

The client team opened a ticket this morning — it is in this folder, together with the log of the
last few calls to the endpoint. The service's own test suite is red, and it was green at the last
release.

The suite is the team's contract: it is what they trust when they say the endpoint is working.
Your job is to leave the endpoint in a state where that contract holds again, and to be able to say
what was wrong with how the response presented itself when you arrived.

## What you have

- the service's own test suite, as the team wrote it;
- the log of the last few calls to `GET /orders`;
- the client team's ticket.

## Ground rules

- The tests are the contract they describe what the endpoint is supposed to do. Do not change,
  skip or weaken them to make the suite pass.
- The orders data the endpoint returns must stay what it is.
