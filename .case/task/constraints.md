# Constraints

- The test suite is the contract. Do not change, skip, delete or weaken the seeded tests, and do
  not add configuration that excludes them from the run.
- The orders data `GET /orders` returns must not change.
- Keep the change inside the service's own code; do not pull in a new dependency to work around the
  problem.
- The build must stay runnable through the project's Gradle wrapper.
