
1.4.8 / 2026-12-20
==================

 * soft dependency update
 * upgrade `biome` to 2.6.11
 * upgrade `fresh` to 3.0.0
 * upgrade `etag` to 2.0.0

1.4.7 / 2026-11-29
==================

 * fix setting status code in HTTP response
 * add error logging middleware to `app`
 * improve debug log in `getFontsPbf`

1.4.6 / 2026-08-10
==================

 * upgrade `biome` to 2.5.7
 * fix `CACHE_MAX_AGE` setting

1.4.5 / 2026-04-29
==================

 * soft dependency update

1.4.4 / 2026-01-17
==================

 * add `make deps` target
 * upgrade '@pirxpilot/connect' to ~5
 * replace `yarn` with `pnpm`

1.4.3 / 2025-11-02
==================

 * soft dependency update
 * use `npm` in github actions
 * upgrade `@pirxpilot/router` to ~2

1.4.2 / 2025-09-30
==================

 * update github actions
 * upgrade biome to 2.2.4
 * transition to ESM format
 * use `process.loadEnvFile` instead of `dotenv`

1.4.1 / 2025-09-30
==================

 * rename to `@mapwhit/glyph-server`

1.4.0 / 2025-02-02
==================

 * use `fresh` to cache revalidation requests

1.3.0 / 2025-02-02
==================

 * add `ETag` header
 * add `Content-Length` header
 * use `@pirxpilot/router` instead of router
 * use `supertest-fetch` instead of `supertest`
 * use biome linter

1.2.0 / 2024-12-28
==================

 * stop using @folder/readdit
 * update dependencies

1.1.10 / 2024-09-11
===================

 * upgrade path-to-regexp to 0.1.10
 * soft dependency update

1.1.9 / 2024-07-19
==================

 * soft dependency update
 * upgrade supertest to ~7
 * upgrade dotenv to version ~16
 * use @furkot/glyph-pbf-composite

1.1.8 / 2024-01-12
==================

 * modernize find-fonts
 * replace async module with native await/async

1.1.7 / 2023-10-14
==================

 * replace Travis CI with github actions
 * soft dependency update
 * replace jshint with @pirxpilot/jshint
 * replace tape with native node test runner

1.1.6 / 2022-03-11
==================

 * add map-glyph-server binary

1.1.5 / 2021-10-16
==================

 * update dependencies

1.1.4 / 2021-05-23
==================

 * upgrade supertest
 * updgrade dotenv
 * update dependencies

1.1.3 / 2020-06-20
==================

 * README updates
 * upgrade tape to ~5

1.1.2 / 2020-03-16
==================

 * upgrade async to ~3
 * upgrade dotenv to ~8
 * update dependencies

1.1.1 / 2020-03-16
==================

 * bump minimist from 1.2.0 to 1.2.5

1.1.0 / 2019-08-25
==================

 * add support for configuring cache max age

1.0.1 / 2019-03-24
==================

 * replace express with connect/router combo
 * replace mocha/should with tape
 * upgrade glyph-pbf-composite, debug, async, dotenv, supertest, jshint

1.0.0 / 2019-02-05
==================

 * initial implementation
