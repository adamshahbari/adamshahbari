## Adam Shahbari

Software developer and product designer, and founder of
[BARDOS IT SOLUTIONS LTD](https://bardos.co.uk).

I take mobile products from an idea to a release on the App Store and Google
Play: defining the product, designing the interface, building it in Flutter on
Firebase, testing it and maintaining it after launch. Alongside that I build
backend services on the JVM and the test automation around them, with a
preference for tests that run against real dependencies rather than stand-ins.

---

### Products

Released by BARDOS IT SOLUTIONS LTD. The source code for these is private.

**UniX** — a student app for housing, flatmates, a student marketplace, group
projects and tasks, and chat. Live since February 2025.
[Website](https://getunix.app) ·
[App Store](https://apps.apple.com/gb/app/unix-university-x/id6740775299) ·
[Google Play](https://play.google.com/store/apps/details?id=com.unix.com)

**UniX Partner** — the letting-agency side of UniX: listings, viewing requests,
appointments and messaging with students, on the same backend as the student
app. [Website](https://getunix.app/partner) ·
[App Store](https://apps.apple.com/gb/app/unix-partner/id6802002215) ·
[Google Play](https://play.google.com/store/apps/details?id=com.bardos.unix.partner)

**State888** — a daily-balance and activity app that measures the day as work,
sleep and life, with GPS activity recording and a training community, in six
languages including right-to-left Arabic.
[Website](https://state888.app) ·
[App Store](https://apps.apple.com/gb/app/state888/id6793036893) ·
[Google Play](https://play.google.com/store/apps/details?id=com.state888.com)

---

### What I work on

**Mobile development** — Flutter and Dart applications for iOS and Android from
one codebase, including the parts users rarely see: permissions, account
deletion, localisation and right-to-left layouts.

**Firebase and backend integration** — Authentication, Cloud Firestore, Cloud
Storage, Cloud Messaging and Cloud Functions, with Firestore security rules
written so the client is never trusted with what matters.

**Backend services** — Java 21 and Spring Boot services backed by PostgreSQL,
with Flyway migrations, transactional service layers and REST APIs with
consistent error semantics.

**UX/UI and product design** — user journeys, information architecture,
interaction design and design systems in Figma, and the implementation of those
designs.

**Testing** — unit, widget and end-to-end tests; emulator-based contract tests
between connected apps; integration tests against real PostgreSQL with
Testcontainers; black-box API and browser tests with Pytest and Playwright.

**Release and maintenance** — App Store Connect and Google Play Console,
store-policy declarations, versioned releases and ongoing updates.

---

### Public engineering projects

**[cloud-native-orders-platform](https://github.com/adamshahbari/cloud-native-orders-platform)**
— orders and inventory in Java 21 and Spring Boot: atomic stock reservation,
idempotent retries and clear transaction boundaries, covered by 323 tests
against real PostgreSQL.

**[distributed-job-runner](https://github.com/adamshahbari/distributed-job-runner)**
— a job execution system coordinated through PostgreSQL in Python: atomic
claiming with `SELECT … FOR UPDATE SKIP LOCKED`, leases, crash recovery,
retries with backoff and idempotent submission.

**[engineering-spec-platform](https://github.com/adamshahbari/engineering-spec-platform)**
— a service for authoring, versioning, reviewing and validating technical
specifications, with immutable versions and a configurable validation engine.
Java 21, Spring Boot, PostgreSQL; 49 tests including Testcontainers integration
tests.

**[specctl](https://github.com/adamshahbari/specctl)** — a command-line tool
that validates, lints, compares and renders specifications held as YAML or
JSON, with machine-readable output and exit codes for CI. Java 21, Picocli;
111 tests.

**[spec-analysis-engine](https://github.com/adamshahbari/spec-analysis-engine)**
— graph analysis over requirement dependencies: cycle detection with Tarjan's
algorithm, reachability, depth and metrics, with text, JSON and Graphviz
output. Scala 3; 126 tests.

**[cross-platform-test-lab](https://github.com/adamshahbari/cross-platform-test-lab)**
— a black-box test suite for the specification platform: 88 REST API tests and
20 browser tests with Playwright, with reports and failure evidence uploaded by
CI. Python, Pytest.

---

### Technologies

| Area | Technologies |
|---|---|
| Languages | Dart, Java, Python, Scala, SQL |
| Mobile | Flutter, iOS (Xcode), Android |
| Cloud and backend | Firebase, Spring Boot, REST APIs, JPA, Flyway |
| Databases | Cloud Firestore, PostgreSQL |
| Testing | Flutter tests, JUnit 5, Testcontainers, Pytest, Playwright |
| Build and delivery | Gradle, sbt, Docker, GitHub Actions, App Store Connect, Google Play Console |
| Design | Figma, UX/UI, design systems |
