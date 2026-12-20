# Unofficial Rattle ecosystem: phases, feasibility and status

Unofficial and experimental; not affiliated with Anthropic. Status is as of 2026-12-20 and only records what was run.
The seven existing rattle-tools repositories are read-only for this work; nothing here is published.

## Findings that shape the plan (read-only audit)
- Upstream (pinned `3237c14`): generics, traits (named impls), closures and `async` exist; `std` has collections, io, fs, net (TCP/UDP), thread, sync, task, process, time, fmt, path, env, ffi. There is **no** JSON, HTTP, regex, serde, TOML, UUID, base64 or registry upstream. Dependencies are Bazel modules. `str`, `[T]` and `dyn` are library pointer types, so Rust idioms cannot be assumed. Sockets are only usable from `#[unconfined]` functions.
- A Rust-dialect (`.rs`) crate can call a `.rt` crate; a proved build of Rust-dialect code establishes memory safety only. Functional properties need `.rt` code with `ensures` clauses plus a spec and, for loops, invariants (`proofs/Invariants.antt`) and sometimes hand-written goals (`proofs/Goals.antt`).
- **Existing community work overlaps heavily**: jsl/cascabel (web framework, proved JSON, UUID, crypto with base64, HTTP, logging, SQLite/PostgreSQL, authorization, OpenAPI output) with its Shed package manager; snekpm and hiss (package managers); several prebuilt toolchains. Their claims were read from READMEs, not re-run. The owner chose to build the planned projects independently anyway. Not found anywhere: regex, a standalone TOML parser.

## Phases
| # | Phase | Feasibility | Depends on | Limits | Acceptance criteria | Status |
|---|---|---|---|---|---|---|
| 1 | rattle-json | High for a parser; medium-hard for a full correctness proof | toolchain image | proofs of functional behaviour are per-function, hand-guided | parser accepts exactly RFC 8259 (tests + proof), round trip proved, depth bounded | parser + 18 tests; 3 scanners proved (total, in bounds, counted bytes pass the test); maximality, grammar spec, round trip **not** done |
| 2 | conventions + template | High | – | CI can only run after rattle-package is published | generator + tests; every library has the same files | done locally (`rattle-library-template`, 17 checks); CI linted with actionlint, **never run** |
| 3 | rattle-package | High (wrapping Bazel) | toolchain image | no features/build scripts/workspaces/remote registry | init/add/remove/lock/tree/build/test/verify/publish work; lock reproducible; integrity checked | implemented; 39 unit tests; build, verify and test run end to end in the 0.2.0-full image |
| 4 | rattle-registry | Medium | rattle-package | needs hosting decisions; website repo is protected | index format, checksums, proof status, immutable versions, consumer integration | **format + directory registry only** (inside rattle-package); no server, no HTTPS, no catalog, no website integration |
| 5 | rattle-base64 | High | – | – | RFC 4648 vectors, strictness, round trip | implemented (Rust dialect), 38 checks, memory-safety proof only |
| 6 | rattle-uuid, rattle-toml, rattle-log, rattle-regex | High (uuid, toml), medium (log, regex) | json/base64 not needed | regex engine design (automata, no backtracking blowup) needs care | tests against published vectors; stated proofs | **not started** |
| 7 | rattle-http (client/server primitives) | Medium | std net, `#[unconfined]` | async/runtime story unclear; TLS absent upstream | request/response parser with tests and proofs; loopback server test | **not started** |
| 8 | rattle-crypto | Medium-hard | – | constant-time claims cannot be proved by the contract system alone; must not be called secure | published test vectors; each claim labelled proved/tested | **not started** |
| 9 | rattle-core, rattle-web, rattle-db, rattle-security, rattle-runtime, rattle-boot | Depends on 5-8; should stay explicit (no reflection) | the above | only features the compiler supports; no reflection; DB drivers need FFI/foreign assumptions | each is introduced only when its foundations exist and pass | **not started**; deliberately deferred |

## Order of work from here
1. rattle-json: maximality proofs, then a grammar spec and validator (largest value; also tests the proof workflow).
2. rattle-uuid and rattle-toml (small, independent), then rattle-regex.
3. Remote registry transport + catalog generator (read-only, built outside the website repository), after a hosting decision.
4. rattle-http parser, then rattle-core only when 1-3 are solid.
