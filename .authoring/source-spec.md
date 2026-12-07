# Source spec — "The orders endpoint declares the wrong media type"

Evaluator-side specification (never shipped to the learner). It says what the case project must *be*
so that `.case/` is true of it. The companion `source-plan.md` says how to get there, step by step.

- Case id/version: `1.0.0` · type `diagnostic` · 40 min · language `en`
- Scenario: **greenfield** — the tree holds only `.case/` and one git commit; the source is built
  from scratch.
- Declared technology: `probe-0e3e3cfe@1`; its single live component
  `concept:probe-0e3e3cfe.media-type` (fetched, version `1`) is the whole vocabulary the source is
  grounded in.
- Two terminal states: **starter** on `main` (frozen ref `v1.0.0` is cut at publish) and
  **solution** on the local branch `case/solution-v1.0.0`.

---

## 1. Project

### 1.1 What it is and does

A small Kotlin HTTP service — the team's *orders service*. It starts an HTTP server on port `7000`,
registers one route, `GET /orders`, and answers with the orders as a JSON array. Every request is
recorded in an access log; the server prints those lines to stdout.

The situation fiction (`.case/situation/`) is the story the tree must tell:

| Fiction | What the tree must contain |
| --- | --- |
| `01_intro.md` — "a Kotlin HTTP service with one endpoint, `GET /orders`" | exactly one route, on `/orders`, in `src/main/kotlin/orders/App.kt` |
| `02_ticket.md` — client gets `200`, sees the orders array as raw bytes, its JSON parser never runs | the handler writes a JSON array and declares its media type by hand; the type a client reads is a header value, not something derived from the bytes |
| `03_log.md` — `GET /orders -> 200 (text/plain)  31 bytes`, three identical lines | one log line per request in exactly that shape: `GET /orders -> <status> (<declared media type>)  <n> bytes`; the byte count equals the UTF-8 length of the body the endpoint serves, and the served payload is **31 bytes** |
| `01_intro.md` — "the service's own test suite, which is red" | `src/test/kotlin/orders/ContentTypeTest.kt`, one seeded media-type test, no skips |
| — | `README.md` in the team's voice: what the service does, how to run it (`./gradlew run`), how to test it (`./gradlew test`). No mention of headers, media types or the defect. |

The 31-byte requirement fixes the fixture. The payload the endpoint serves is the JSON array

```
[{"id":1,"total":42.0,"qty":3}]
```

which is exactly 31 UTF-8 bytes, so the three log lines in `03_log.md` are literally true of the
running service.

### 1.2 API surface — grounded, and what must be verified

Every API shape below comes from the fetched `concept:probe-0e3e3cfe.media-type` component
(`code_example`, `terminology_mapping`) or from the fetched technology description. Nothing is
invented; values the fetched content does not pin are marked **[verify]** and are resolved against
the real toolchain by a named plan step.

From the `code_example` / `terminology_mapping`:

- write side — `HttpServer(7000)`; `server.get("/orders") { exchange -> … }`;
  `exchange.header("Content-Type", "<media type>")`; `exchange.body("<payload>")`; `server.start()`.
  The header field name is the literal string `"Content-Type"`; its value is a plain Kotlin string
  (the tool has no media-type type, no registry check, no constant).
- read side — a response value exposing `mediaType` (a convenience over reading that one header),
  consumed by the test as `assertEquals("application/json", response.mediaType)`.
- gate — `./gradlew test` / `./gradlew test --info`.

The project therefore ships these names as its own thin surface: `HttpServer` (constructor takes the
port; `get(path, handler)`; `start()`), an exchange object with `header(name, value)` and
`body(text)`, an `App.kt` `main` that wires the route and starts the server, and a test-side facade
whose `request(path)` returns a response carrying `mediaType`, so the seeded test drives the
production handler in-process and the suite never binds a port.

**[verify]** — resolved by the creator at build time, never guessed:

- **The HTTP library line and its coordinates.** The declared toolchain names no HTTP server
  library (`gradle`, `kotlin`, `junit` and a `jdk` floor only), and `probe-0e3e3cfe` is a
  vocabulary technology, not a downloadable artifact. The build pins one real implementation line
  and the project's thin surface sits on top of it; the pinned line, its artifact coordinates and
  its own API are confirmed against that library's documentation before the surface is written.
  **This is a plan gap, flagged in the digest — not a value to be invented here.**
- **The exact Gradle/Kotlin DSL spellings** (wrapper line, plugin coordinates, `jvmTarget`/Java
  compatibility settings, `testLogging` block, BOM coordinates) — confirmed against the Gradle 9 and
  Kotlin 2 documentation when the build file is written.
- **The assertion helper's import** used by the seeded test (`assertEquals`): the fetched example
  shows the call, not its import; the build's resolved test artifacts decide it.

### 1.3 Stack and version rules

| Tool | Line | Provided by | Rule the build must satisfy |
| --- | --- | --- | --- |
| JDK | **21** (minimum) | learner | the build compiles and the gates run on JDK 21 **or newer**: Java/Kotlin production is targeted at 21 bytecode, and no toolchain pin demands exactly JDK 21. The effective ceiling is whatever the pinned Gradle 9 line itself runs on — a build tool supports only the runtime lines it knows. |
| Gradle | **9** | project | the project's own wrapper (`./gradlew`, `gradlew.bat`, `gradle/wrapper/`) carries the newest 9.x release available when the build is created. The learner installs no Gradle. |
| Kotlin | **2** | project | the Kotlin JVM plugin at the newest 2.x release available at creation time. |
| JUnit | **5** | project | the JUnit 5 BOM (newest 5.x) plus `junit-platform-launcher` on the test runtime — without the launcher, a Gradle 9 `test` task does not run the platform tests. |
| HTTP library | *unnamed* | project | pinned by the build; see the **[verify]** gap above. |

Hard rules for the build files:

- **No patch pins.** Every version the spec names is a *major line*; the build resolves an actual
  release of that line at creation time and pins what it resolved. No fabricated patch version
  anywhere, and no dependency outside the lines above (the project adds no JSON library: the
  fetched `code_example` writes the body as a literal string, so the fixture is rendered to JSON in
  `Orders.kt`, and the learner's "do not pull in a new dependency" constraint stays trivially true).
- **Test events must be logged.** The `test` task in `build.gradle.kts` carries
  `testLogging { events "passed", "failed" }`. The automated gate's passing condition requires the
  run to *list the seeded test as `PASSED`*, which is only observable if the build reports per-test
  events; `--info` alone does not satisfy this without the block.
- **The whole suite runs.** No `filter`, no `exclude`, no `onlyIf`, no `@Disabled`/`@Ignore`, no
  `@Tag`-based exclusion — the exemplary rubric rung requires that nothing is skipped or excluded.
- **`.gitignore` covers build outputs** — `.gradle/`, `build/` — so the starter branch starts from a
  known state and every gate runs against source, not artifacts.

### 1.4 Layout

```
.
├── .case/                                  (already present — never modified, never branched)
├── .gitignore                              (.gradle/, build/, .authoring/)
├── README.md                               (team voice; no spoilers)
├── settings.gradle.kts
├── build.gradle.kts                        (Kotlin 2, JUnit 5 BOM + launcher, testLogging, JVM 21 target)
├── gradlew  gradlew.bat  gradle/wrapper/   (Gradle 9 line)
└── src/
    ├── main/kotlin/orders/
    │   ├── Orders.kt                       (fixture + JSON rendering of the 31-byte array)
    │   ├── HttpServer.kt                   (HttpServer(port), get(path, handler), start(); Exchange.header/body)
    │   ├── RequestLog.kt                   (renders "GET /orders -> 200 (<media type>)  <n> bytes")
    │   └── App.kt                          (main: route GET /orders, start on 7000)
    └── test/kotlin/orders/
        ├── AppHandle.kt                    (in-process facade: request(path) -> response with mediaType)
        └── ContentTypeTest.kt              (the seeded test; display name exactly "answers with a JSON media type")
```

`.authoring/` (these two documents) is authoring material and is ignored by the project's
`.gitignore` so that no learner-visible ref ever carries it.

---

## 2. Starter state — branch `main` (and the `v1.0.0` ref cut from it at publish)

This is the inline contract the source work must realize. It states the contract; it is not an
observation of a tree that does not exist yet.

### 2.1 Failing test — exactly one, by name

- **Test id, as `known_state.yaml` writes it:** `ContentTypeTest > answers with a JSON media type`.
- **Where it lives:** `src/test/kotlin/orders/ContentTypeTest.kt`, a top-level class named
  `ContentTypeTest` (no `@Nested`), one test method declared with the backticked name
  `` fun `answers with a JSON media type`() ``, and **no** `@DisplayName` — so Gradle renders the
  id as `ContentTypeTest > answers with a JSON media type` in its output.
- **What it asserts:** `assertEquals("application/json", response.mediaType)` where `response` is
  what the in-process facade returns for `GET /orders`. The comparison is an exact string match, as
  in the fetched example.
- **How it must fail on this branch:** the handler in `App.kt` declares
  `exchange.header("Content-Type", "text/plain")` and then writes the 31-byte JSON array, so the
  assertion fails on the declared label. The failure message names both values — expected
  `application/json`, actual `text/plain` (the exact punctuation is whatever the resolved assertion
  helper prints). It must fail **for the media-type assertion only**: no exception, no compile
  error, no missing class, no port bind.

### 2.2 Build status

- `build_status: failing` — `./gradlew test --info` exits non-zero and prints at least one `FAILED`
  line, that line being the seeded test above.
- Nothing else fails: every other task (`compileKotlin`, `compileTestKotlin`, `classes`, `jar`,
  `run`) succeeds, and the suite (`ContentTypeTest`) contains exactly this one test, so there is no
  collateral failure and no second red test.
- **Known errors:** `starter_state/known_state.yaml` declares none — no error text, no stack trace,
  no runtime exception is part of the contract. The only observable is the failing test.

### 2.3 What must **not** be in the starter tree

- The fix: the string `application/json` must appear **nowhere** under `src/main/` — not in the
  handler, not in a comment, not in `Orders.kt`, not in `RequestLog.kt`.
- No `DIAGNOSIS.md` (it is the learner's deliverable; the starter ships only the *path*, declared in
  `.case/task/deliverables.yaml`, which is present on every ref).
- No hint in `README.md`, comments, TODOs, `git` history, commit messages or branch names: nothing
  may say "wrong content type", "should be JSON", "media type", "the header is the bug", or show a
  diff from a working version. The history-rewrite step in the plan exists to guarantee this.
- No disabled/skipped/incomplete test, no `@Ignore`, no excluded task, no `x`-prefixed test name.
- No `.authoring/`, no solution branch content, no `answer`/`solution` files.

### 2.4 What must be present

- `.case/` complete and byte-identical to the state it has on `case/solution-v1.0.0` — the contract
  lives on every ref and is never branched or edited by the source work.
- The whole tree of §1.4 except `DIAGNOSIS.md`, with `App.kt` declaring `text/plain`.

---

## 3. Solution state — branch `case/solution-v1.0.0`

Local branch, `visibility: post_completion`; publishing it is `/fito-publish-case`'s job.

### 3.1 The move (evaluator-side)

`App.kt`'s `/orders` handler declares the media type the body actually is:
`exchange.header("Content-Type", "text/plain")` → `exchange.header("Content-Type", "application/json")`.
The payload, the route, the log format, the fixture, the tests and the build are unchanged — the
orders data `GET /orders` returns must not change. `application/json` takes no `charset` parameter
(the format fixes UTF-8). Nothing else in the suite depends on the header, so this one value is the
whole repair.

### 3.2 Gates — verbatim from `.case/rubric.yaml`

| Criterion | Weight | Method | Command / subject | Passing condition (verbatim) |
| --- | --- | --- | --- | --- |
| `media-type-repair` — "The orders endpoint's response describes itself truthfully" | 70 | automated | `./gradlew test --info` | "The command exits 0, prints BUILD SUCCESSFUL, prints no FAILED line, and lists the seeded media-type test as PASSED." |
| `media-type-diagnosis` — "The diagnosis names the disagreement, not the symptom" | 30 | ai | the written `DIAGNOSIS.md` (deliverable `written_explanation`, `path: DIAGNOSIS.md`) | scored at COMPREHENSION against the criterion's levels: achieved = explains that the endpoint declared a media type that does not describe its own body and that the failing assertion is the check on that claim; exemplary = also distinguishes the declared label from the actual bytes and notes that nothing in the subject verifies the two agree; partial = "the media type was wrong" with no relation between label and bytes; not achieved = blames the payload, the routing or the test, or narrates the edit alone. |

`media-type-repair` has four observable clauses, and the solution branch satisfies all four on one
full run: exit code 0, a `BUILD SUCCESSFUL` line, no line containing `FAILED`, and a line naming
`ContentTypeTest > answers with a JSON media type` together with `PASSED`. The last clause is what
makes `testLogging { events "passed", "failed" }` load-bearing (§1.3). The run goes through the
wrapper, never a system Gradle.

`media-type-diagnosis` has no command; its subject is a file at the repository root named
`DIAGNOSIS.md`. The solution branch carries an exemplar of it (§4 of the plan).

### 3.3 Deliverables the solution demonstrates

| Deliverable (`.case/task/deliverables.yaml`) | Realized in the solution branch by |
| --- | --- |
| `code_change` — "The orders endpoint's response declares a media type that describes the body it carries." | `src/main/kotlin/orders/App.kt`: the handler declares `application/json` for the JSON array it writes. |
| `tests_passing` — target `./gradlew test` | the full suite green on `case/solution-v1.0.0`; the stricter gate `./gradlew test --info` passes its condition above. |
| `written_explanation` — path `DIAGNOSIS.md` | `DIAGNOSIS.md` at the repository root, exemplary-level diagnosis (declared label vs. actual bytes; no built-in verification; the failing assertion as the check on the claim). Absent from `main`. |

### 3.4 Invariants

- `.case/` identical to `main` (`git diff main case/solution-v1.0.0 -- .case` → empty).
- `DIAGNOSIS.md` present here, absent on `main`.
- Payload bytes, route, log format, test source and build files identical to `main` except the one
  media-type string in `App.kt`.
- The branch is local; no ref named `v1.0.0` is created by the source work.

---

## 4. Constraints

From `.case/task/constraints.md` (these bind the *finished* project, including the solution):

- The test suite is the contract: the seeded test is not changed, skipped, deleted or weakened, and
  no configuration excludes it from the run.
- The orders data `GET /orders` returns must not change — the solution must not touch the payload.
- The change stays inside the service's own code; no new dependency is pulled in to work around the
  problem.
- The build stays runnable through the project's Gradle wrapper.

Imposed by the situation fiction and by the gates:

- One endpoint only (`GET /orders`), one route, one log-line format, and a 31-byte body so
  `03_log.md` reads true of the running service.
- The build logs test events; the whole suite runs; the seeded test's display name is
  `answers with a JSON media type` inside top-level class `ContentTypeTest`.
- Version rules of §1.3: one release per declared major line, resolved at creation time, no
  fabricated patches; JDK 21 is a floor with no build-imposed ceiling.
- No learner-visible ref carries `.authoring/`, any solution content, or a git history from which
  the fix can be read.
- The source work never edits, moves or branches `.case/`.
