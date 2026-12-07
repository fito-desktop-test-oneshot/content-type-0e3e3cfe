# Ticket #4127 — orders client rejects the response

**Reported by**: Client team (orders dashboard)
**Severity**: High — the dashboard cannot list orders
**Environment**: staging, service `orders`, endpoint `GET /orders`

## What happens

The dashboard calls `GET /orders`. The call comes back `200` with what looks like our orders data:
printing the raw bytes shows the orders array, exactly as before. Our HTTP client then refuses the
response — it will not hand the body to the orders parser and logs the refusal as a parse error.

## What we expected

The response to be readable as the orders data it carries, without our client having to guess or to
be told out of band what the bytes are.

## Notes

- Reproduces on every call, not intermittently.
- The service's own tests are failing in CI; we assume it is related.
- Nothing changed on our side: same client, same parser, same version as the last release.
