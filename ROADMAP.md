# Unofficial Rattle ecosystem: phases, feasibility and status

Unofficial and experimental; not affiliated with Anthropic. Status is as of 2026-12-20 and only records what was run.
The seven earlier rattle-tools repositories are read-only for this work. The new libraries are published as separate repositories under rattle-tools.

## Findings that shape the plan (read-only audit)
- Upstream (pinned `3237c14`): generics, traits (named impls), closures and `async` exist; `std` has collections, io, fs, net (TCP/UDP), thread, sync, task, process, time, fmt, path, env, ffi. There is **no** JSON, HTTP, regex, serde, TOML, UUID, base64 or registry upstream. Dependencies are Bazel modules. `str`, `[T]` and `dyn` are library pointer types, so Rust idioms cannot be assumed. Sockets are only usable from `#[unconfined]` functions.
- A Rust-dialect (`.rs`) crate can call a `.rt` crate; a proved build of Rust-dialect code establishes memory safety only. Functional properties need `.rt` code with `ensures` clauses plus a spec and, for loops, invariants (`proofs/Invariants.antt`) and sometimes hand-written goals (`proofs/Goals.antt`).
- **Existing community work overlaps heavily**: jsl/cascabel (web framework, proved JSON, UUID, crypto with base64, HTTP, logging, SQLite/PostgreSQL, authorization, OpenAPI output) with its Shed package manager; snekpm and hiss (package managers); several prebuilt toolchains. Their claims were read from READMEs, not re-run. The planned projects are built independently anyway. Not found anywhere: regex, a standalone TOML parser.

## Phases
| # | Phase | Feasibility | Depends on | Limits | Acceptance criteria | Status |
|---|---|---|---|---|---|---|
| 1 | rattle-json | High for a parser; medium-hard for a full correctness proof | toolchain image | proofs of functional behaviour are per-function, hand-guided | parser accepts exactly RFC 8259 (tests + proof), round trip proved, depth bounded | parser + 18 tests; 3 scanners proved (total, in bounds, counted bytes pass the test); maximality, grammar spec, round trip **not** done |
| 2 | conventions + template | High | – | CI can only run after rattle-package is published | generator + tests; every library has the same files | done locally (`rattle-library-template`, 17 checks); CI linted with actionlint, **never run** |
| 3 | rattle-package | High (wrapping Bazel) | toolchain image | no features/build scripts/workspaces/remote registry | init/add/remove/lock/tree/build/test/verify/publish work; lock reproducible; integrity checked | implemented; 39 unit tests; build, verify and test run end to end in the 0.2.0-full image |
| 4 | rattle-registry | Medium | rattle-package | no upload API, signing, search; website repo untouched | index format, checksums, proof status+scope, immutable versions, consumer integration | **implemented as a Git repository** (`rattle-tools/rattle-registry`): 13 packages, checker, deterministic catalog (json+html), CI; rattle-package resolves from it (`git+URL`), end-to-end build tested; no HTTPS-only transport, signatures or website integration (design doc only) |
| 5 | rattle-base64 | High | – | – | RFC 4648 vectors, strictness, round trip | implemented (Rust dialect), 38 checks, memory-safety proof only |
| 6 | rattle-uuid | High | – | no clock, no randomness; v1/v3/v5/v6/v8 absent | RFC 9562 forms, strict parse | implemented, 27 checks |
| 6 | rattle-toml | High | – | no date-times, no serializer; `toml-test` suite not run | parses TOML documents; rejects invalid ones | implemented, 68 checks |
| 6 | rattle-log | High | – | formatting only; no sinks | no raw control characters in lines; secrets redacted | implemented, 20 checks (tested, not proved) |
| 6 | rattle-regex | Medium | – | byte semantics; no captures, backrefs, lookaround | linear-time matching, limits enforced | implemented, 133 checks; a real bug found by tests and fixed |
| 7 | rattle-http | Medium | std net, `#[unconfined]` | sequential blocking server, no TLS, no keep-alive, no concurrency | strict parsers, smuggling cases, limits, loopback round trip | request/response parsers, builder, blocking server and client; 70 checks incl. loopback; nothing proved beyond memory safety |
| 8 | rattle-crypto | Medium-hard | – | not audited; constant-time not proved or measured | published vectors | SHA-256 + HMAC, 20 checks vs NIST/RFC vectors; nothing else |
| 9a | rattle-core | Medium | rattle-toml | explicit wiring only; no reflection/DI container; no verification contracts yet | typed config, error type, dependency-ordered lifecycle with rollback | implemented, 30 checks |
| 9b | rattle-web | Medium | rattle-http | sequential server underneath; no JSON helpers, sessions, bodies parsing | routing, strict decoding, middleware, deny-by-default policies | implemented, 49 checks (policy property checked exhaustively on a small domain, not proved) |
| 9c | rattle-db | Hard | – | **no driver**: SQLite impossible with the current toolchain images (no library, `#[link]` refused); PostgreSQL protocol codec only, never run against a real server | injection-proof query builder, byte-exact message codec | builder + codec, 58 checks |
| 9d | rattle-security | Medium | rattle-crypto, rattle-base64 | not audited; no randomness/clock inside; PBKDF2 only | vectors vs an independent implementation | PBKDF2 password hashing + signed tokens, 40 checks |
| 9e | rattle-runtime | Medium | std threads | no scheduler/async: std has no condition variable or channel | bounded, ordered parallel execution | `run_bounded`, `parallel_map`, 8 checks |
| 9f | rattle-boot | Medium | all of the above | one project kind (web app); no database/security wiring | generated app builds from the public registry and answers HTTP | generator + e2e script passed; 8 unit tests |

## Order of work from here
1. rattle-json: maximality proofs, grammar spec, validator, round trip; then publish it to the registry (its dependency is by path today).
2. Run real servers: PostgreSQL driver (needs a container and SCRAM-SHA-256), differential/conformance suites for regex, toml and http.
3. `.rt` crates with contracts for the hot loops (base64, uuid, regex, the lifecycle ordering, the policy decision) so that "verified" means more than memory safety.
4. HTTPS-only registry transport, signed index entries, website integration (owner decision).
