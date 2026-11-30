# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.11.0] - 2026-11-30

### Fixed

- Crash (`TypeError: Cannot convert undefined or null to object`) when a
  resource returns no data or its `responsePath` does not resolve. empty
  responses now produce an empty result.


## [0.10.0] - 2026-11-20

### Breaking

- `Client.secrets` values are now wrapped in `Secret` (`Redacted<S>`).
- `Resource.urls` entries include a `displayUrl` with secrets masked.
- `Resource.authHeaders` returns `Secret` values.

### Added

- Secrets support: `Secret`, `wrapSecrets`, `reveal`, `revealSecrets`. Secrets
  are masked in logs and errors and revealed only when a request is sent.
- `Resource` `body` accepts a function or a plain JSON object.
- `BearerAuth.body` for credentials sent to `tokenUrl`.
- `tokenResponseKeys.token` accepts `{ header }` to read the token from a
  response header.
- `BearerAuth.headers` accepts a plain object.
- `pa` unit for `pressure`.
- More detailed debug logging in the API reader.

### Changed

- Bearer login now works with indexed resources, resources sharing a
  `tokenUrl` share one login.
- HTTP 2xx response counts as success, not just `200`.

### Fixed

- `Resource` bodies are now sent with requests.


## [0.9.0] - 2026-09-14

### Breaking

- `meta.schema` in the output is now `"transform"` instead of `"v0.1"`. Consumers
  checking that value will need updating.

### Added

- Geohash-derived location IDs. Setting `useGeohash = true` on a client derives
  `siteId` from each row's coordinates when a stable unique identifier.
- Static `Client.info()` method  which instantiates and sets up the subclass to generate
  configuration JSON.

### Fixed

- `translateKey` now reports bare `boolean` and `number` mappings as `constant`
  rather than mislabelling them, tolerates `null`, and no longer throws when a
  `ParseFunction` fails on an empty record.

### Changed

- `translateKey` was pulled out from `Client.info()` into a module-level
  function.

## [0.8.0] - 2026-08-26

### Breaking
- `datetimeFormat` option in client no longer defaults to `yyyy-MM-dd'T'HH:mm:ssZZ`,
  now is optional and defers default to `Datetime` to resolve to Luxons default ISO 8601.

### Added

- `Datetime` `format` option now accepts new named constants `ISO_UTC`,
  `SQL_UTC`, and `SQL_NAIVE`, alongside raw Luxon format strings.

### Fixed

- Inputs ending in `Z` now parse under formats containing `ZZ` the suffix is
  normalized to `+00:00` before parsing.

## [0.7.0] - 2026-08-21

### Breaking

- `json` and `xml` are no longer re-exported from `/node` and `/browser`,
import from `/core`.

### Fixed

- `@types/geojson` and `@types/luxon` moved to dependencies.
- Browser bundle now targets ES2023.
- `Datetime.now()` with an invalid timezone now throws instead of failing.

### Added

- Type exports: `DataContext`, `FileReaderParameters`, `FileSystemReaderParameters`, `ParserMethods`, `ReaderMethods`.

### Changed

- `/browser` now ships `.mjs`/`.d.mts`, matching other entries. No import changes.

## [O.6.2] - 2026-08-21

### Changed
- no API changes, only bundler fixes.

## [O.6.1] - 2026-08-21

### Changed
- no API changes, only bundler fixes.

## [O.6.0] - 2026-08-21

### Added
- LICENSE and NOTICE for Apache 2.0 license
- `ndjson` parser

### Changed
- `now` static method for `Datetime` to support `timezone` parameter.

## [0.5.0] - 2026-08-19

### Added
- `Client`, `NodeClient`, and `BrowserClient` now accept a generic `secrets` type parameter (`Client<R, P, S>`), letting subclasses declare an interface for API keys/tokens/credentials.
- New `datetimeType` client option (`"string" | "seconds" | "milliseconds"`) for parsing Unix timestamps directly.
- `Resource` now accepts a `context` option for access context from parameters or previous data.
- New `ConfigError` and `DatetimeError` error classes.
- `pressure` parameter now supports an `mmhg` unit converter, and its range was widened to `[475, 1100]`.

### Changed
- **Breaking:** All generated keys (`Location`, `System`, `Sensor`, `Measurement`, `Flag`) now use `/` as the segment delimiter instead of `-` (e.g. `provider/siteId` instead of `provider-siteId`). Any code or downstream consumers that parse or compare these keys will need to be updated.
- **Breaking:** `System.manufacturerName`/`modelName` no longer default to the string `"default"`, defaults to `undefined.` slashes and colons stripped/collapsed are sanitized before being used in a key.
-  Measurement processing checks blank values through a single `isBlank()` check.

### Fixed
- `Coordinates` no longer incorrectly rejects a valid `(0, 0)` coordinate.

## [0.4.0] - 2026-06-26

### Added

* Added `jmespath()` helper function as the preferred method to define a JMESPath query.
* Added `constant()` helper function as the preferred method to define a constant.
* Performance optimization flag `"sideEffects": false` to `package.json` to
improve bundler tree-shaking capabilities.

### Changed

* **[BREAKING]** Changed package name from `openaq-transform` to `@openaq/transform`
* **[BREAKING]** Renamed all mapping properties on the `Client` configuration
and instance levels to drop the `Key` suffix for cleaner naming conventions:
  * `locationIdKey` to `locationId`
  * `locationLabelKey` to `locationLabel`
  * `parameterNameKey` to `parameterName`
  * `parameterValueKey` to `parameterValue`
  * `flagsKey` to `flags`
  * `yGeometryKey` to `yGeometry`
  * `xGeometryKey` to `xGeometry`
  * `geometryProjectionKey` to `geometryProjection`
  * `manufacturerKey` to `manufacturer`
  * `modelKey` to `model`
  * `ownerKey` to `owner`
  * `datetimeKey` to `datetime`
  * `licenseKey` to `license`
  * `isMobileKey` to `isMobile`
  * `loggingIntervalKey` to `loggingInterval`
  * `averagingIntervalKey` to `averagingInterval`
  * `sensorStatusKey` to `sensorStatus`
* Made `PARAMETERS` map available as export and configurable at the `Client`.
* Updated mapping properties to support accepting primitive literals (`boolean`,
`number`, or `ConstantValue`) as constants when dynamic lookups or function
maps are unnecessary.
* Changed signature for JMESPath PathExpressions, removing `expression` field
in favor of `value`.
* Enforced a stricter, updated minimum Node runtime engine requirement based on 
[security releases](https://nodejs.org/en/blog/vulnerability/june-2026-security-releases)
* Replaced the internal `debug` logger utility with the `obug` library for core
client diagnostic logging.

