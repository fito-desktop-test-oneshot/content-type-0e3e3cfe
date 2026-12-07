# Solution notes (evaluator only)

## Intended approach

The endpoint's handler sets the response's `Content-Type` header to `text/plain` while the body it
writes is a JSON array. The intended fix declares the media type the body actually is —
`application/json` — and leaves the payload untouched. Any equivalent change that makes the declared
type match the bytes earns the APPLICATION award; nothing else in the suite depends on the header.

## What each criterion should see

- `media-type-repair` (automated, `./gradlew test --info`): the command exits 0, prints
  `BUILD SUCCESSFUL`, prints no `FAILED` line, and lists `ContentTypeTest > answers with a JSON
  media type` as `PASSED`. The seeded test asserts `application/json`; it goes green with the fix.
  The run must go through the Gradle wrapper.
- `media-type-diagnosis` (ai): the learner's `DIAGNOSIS.md` explains that the response declared a
  media type that does not describe its body, and that the failing assertion is the check on that
  claim. A narrative of the edit alone scores at most partial; a correct fix with no diagnosis
  scores 0. A diagnosis that blames the payload, the routing or the test scores 0.

## Source-work requirements carried forward

- The Gradle build must log test events (`testLogging { events "passed", "failed" }`): without it,
  the automated criterion's top two rungs cannot be told apart from the command's output.
- The service must pin its HTTP library in the Gradle build — the toolchain declares no line for
  it, and `artifacts.yaml` stays empty until the tree exists.
- The seeded test must fail on the starter branch for exactly this reason (the media-type
  assertion), so `known_state.yaml`'s `failing_tests` entry stays true of the finished tree.
