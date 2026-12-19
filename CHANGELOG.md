# @lam/vulture/std-plugin Changelog

All notable changes to `@lam/vulture/std-plugin` are documented here.

## [2.1.0] - 2026-12-19

### Changed

- Requires `lamc` 5.0 (`[compatibility] lamc = ">=5.0, <6"`): the compiler
  written in Lammergeier. No API change. The test runner checks the same
  range.
- Pins `@lam/vulture` 3.8.0 (its release for lamc 5.0).

## [2.0.6] - 2026-11-14

### Fixed

- `metrics`: the `http_request_duration_seconds` histogram counts each
  request once. Every bucket whose limit was at least the duration was
  incremented and then accumulated again when rendering, so a fast request
  counted 11 times in the `+Inf` bucket and the buckets disagreed with
  `_count` (Prometheus quantiles were wrong). It is counted in its smallest
  bucket and the cumulative `le` buckets end at `_count`.

### Tests

- `tests/stdlib/test_stdlib_session_csrf_health_metrics.lam`: `session` and
  `sessionPlugin` (non-ASCII values, cookie flags, custom name/`Secure`/
  `SameSite`, tampered and unknown cookies, emptied sessions forgotten, 24
  concurrent users from async tasks), `csrf` and `csrfPlugin` (tokens on safe
  methods, missing/mismatched/forged tokens, custom header matched
  case-insensitively, custom safe methods), `healthcheckPlugin` with
  `markReady`/`markNotReady`, and `metricsPlugin` counters and histogram
  (the regression above), all previously untested.
- README: the pinned `@lam/vulture` is 3.0.0 (it said 2.0.1).

## [2.0.5] - 2026-11-03

### Changed

- Compatible with `lamc` 4.x and `@lam/vulture` 3.0.0 (handlers may return
  `html`, `xml`, `json` or `str`): pins `@lam/vulture` 3.0.0 and declares
  `compatibility.lamc = ">=4.0, <5"` (test runner too).

## [2.0.4] - 2026-10-20

### Changed

- Compatible with `lamc` 3.x: `compatibility.lamc = ">=1.18, <4"` (test runner too).
- Pins `@lam/vulture` 2.0.3.

## [2.0.3] - 2026-10-18

### Changed

- Compatible with `lamc` 2.x: `compatibility.lamc = ">=1.18, <3"` (the test
  runner accepts the same range). Tested with `lamc` 2.0.0; no API change.
- Pins `@lam/vulture` 2.0.2.

## 2.0.2 - 2026-10-16

### Fixed

- The `@lam/vulture` dependency pointed at the tag `v2.0.0`, which is not
  published (release tags are plain versions), so installing the package from
  Git failed. It now pins `@lam/vulture` `2.0.1`, the release this package is
  tested with.

## 2.0.1 - 2026-10-15

### Changed

- Discard ignored response-builder results explicitly and mark unused hook
  parameters with `_` so the package passes `lamc` 1.19's semantic check without
  warnings. No API change.

## 2.0.0 - 2026-09-30

### Added

- Configurable `*Plugin(...) -> func(Server)` factories for use with Vulture
  v2's `Server.register`; parameterless installers remain directly registerable.
- Typed Vulture v2 test coverage using `InjectResponse`, `RouteOptions`, typed
  lifecycle APIs, and plugin registration.

### Changed

- Canonicalized documentation-comment delimiters and repaired HTTP terminology
  and compound-word spacing in plugin API prose.
- **Breaking:** renamed `CircuitBreaker.callFn` to `CircuitBreaker.call`. It
  accepts a typed zero-argument callback and retains the existing `Result`
  contract (`CircuitOpen` and `CircuitFailed` errors, `Ok(None)` on success).
- **Breaking:** migrated every class constructor from `__init__` to the Lam 1.18
  `init` convention.
- Migrated plugin installers from direct runtime slice and route mutation to
  Vulture v2's typed handler, hook, route, decorator, and plugin APIs.
- Typed the bearer verifier as `func(str) -> any`; the return remains
  intentionally heterogeneous so applications can store arbitrary claims.
- Moved request logging and server timing orchestration into typed Lam hooks and
  kept cache-control policy entirely in Lam. Existing security-header and
  cache-header precedence behavior is unchanged.
- Replaced legacy dictionary injection results and option helpers in tests with
  typed `InjectResponse` and `RouteOptions` APIs.
- Raised compatibility to Lam 1.18, updated `@lam/vulture` to v2.0.0, and bumped
  this package to v2.0.0.

### Compiler boundary

- Vulture request context is intentionally heterogeneous and `Context.get`
  returns `any`. Lam 1.18 cannot language-narrow that value, so request logging
  and server timing use two private, checked conversion helpers. Native plugin
  state remains private `any`; public executable extension points are typed.

### Testing

- Added installed-package composition coverage for auth, cache control, tracing,
  plugin factories, fluent HTTP calls, and circuit-breaker recovery.

## 1.0.0 - 2026-09-18

### Added

- Initial standalone standard-plugin release for `@lam/vulture` v1.
