# Changelog

## 1.0.5 — 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 8).

## 1.0.4 — 2026-11-04

- Publish patched development dependency metadata and scoped overrides for vulnerable glob matching dependencies.
- Run build and publication workflows on patched supported Node.js releases.
- Derive SBOM, package, and release validation from the current manifest version.

## [1.0.1] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.0 - 2026-08-29

- Continue the exact ISC-licensed graceful-fs 4.2.11 contract.
- Return a mutable reset-aware clone for non-extensible fs namespaces.
- Preserve mixed-copy shared EMFILE/ENFILE array records.
- Schedule retries without synchronous re-entry and accelerate descriptor work
  after close without duplicate callbacks.
- Add a separate absolute-deadline EAGAIN queue for selected idempotent,
  path-owned asynchronous operations.
- Exclude both string and numeric `O_APPEND` flags from whole-operation EAGAIN
  replay.
- Use native stream constructors with an explicit patched `fs` implementation
  to avoid the historical wrapper retention path.
- Preserve native callback `writeFile` validation and large-buffer behavior;
  the rejected pre-validation chunking extension is not shipped.
- Preserve short historical shared-queue records without converting them into
  timed records.
- Add first-party types, provenance records, modern CI, CodeQL, packed runtime
  gates, and downstream compatibility verification.
