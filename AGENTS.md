# cf-butler

A Spring Boot service that watches one Cloud Foundry foundation: it takes inventory of apps, services and users, reports
usage, and can carry out clean-up policies. `docs/` has the guides, linked from `README.md`.

## Commands

Use Java 25, the version in `pom.xml` (`.sdkmanrc` is older).

```bash
./mvnw --batch-mode -Plog4j2 clean verify                    # full build with tests, H2 database
./mvnw --batch-mode -Drdbms=mysql -Plog4j2 clean verify      # the same with MySQL
./mvnw --batch-mode -Drdbms=postgres -Plog4j2 clean verify   # the same with PostgreSQL
```

CI runs all three.

## Rules

- The code is in `src/main/java/org/cftoolsuite/cfapp/`.
- Policies can delete, stop or scale real apps and services. Never run the app against a real foundation, or change how
  policies pick their targets, without asking first.
- A database change needs all three schemas: `h2`, `mysql` and `postgresql` under `src/main/resources/db/`.
- [cf-hoover](https://github.com/cf-toolsuite/cf-hoover) and [cf-kaizen](https://github.com/cf-toolsuite/cf-kaizen)
  read this service's endpoints. Don't rename or remove a field without checking both.
- When an endpoint, setting or policy changes, update `docs/ENDPOINTS.md`, `docs/CONFIGURATION.md` or
  `docs/POLICIES.md`.
- `scripts/deploy*` and `scripts/destroy*` change a real foundation. Ask before running them.
- This repo is public. Never commit a real foundation address, password or token. Keep real values in
  `config/secrets.json`, which Git ignores; `samples/` has examples.
- Dependency updates come from Renovate. Leave them to their own pull requests, unless a security fix needs one.

## Changes

Work on a branch and open a pull request against `main`. A release is started by hand on GitHub, so ask first.
