# AGENTS.md

Guidance for AI coding agents working on KeePassXC, a C++20 / Qt 6 cross-platform password manager (KDBX format).
Human contributors should also read [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md). Keep changes small, focused, and consistent with surrounding code.

## Domain concepts

`Database` contains a tree of `Group`s, which contain `Entry`s. Databases are protected by composite keys and stored as KDBX 3/4 files.

## Code map

| Path | Purpose |
|------|---------|
| `src/main.cpp`, `src/gui/MainWindow.cpp` | GUI app entry point and main window |
| `src/core/` | Data model (`Database`, `Group`, `Entry`), config, utilities |
| `src/format/` | KDBX readers/writers, import/export (**sensitive**) |
| `src/crypto/` | Ciphers, KDFs, hashing, secure memory (**sensitive**) |
| `src/keys/` | Composite keys, passwords, key files, challenge-response |
| `src/gui/` | Qt widgets and dialogs (`DatabaseTabWidget`, `DatabaseWidget` manage DB lifecycle) |
| `src/cli/` | `keepassxc-cli` commands (one class per command, e.g. `Add.cpp`) |
| `src/browser/`, `src/sshagent/`, `src/fdosecrets/`, `src/quickunlock/`, `src/autotype/`, `src/keeshare/`, `src/networking/` | Optional integrations; many are toggled by `KPXC_FEATURE_*` CMake options |
| `src/thirdparty/` | Vendored code; do not modify except for upstream updates |
| `tests/`, `tests/gui/` | QTest unit tests and GUI tests |
| `share/translations/` | Translation sources (generated; see below) |
| `docs/` | AsciiDoc user guide and man pages |

Discovering patterns: find a similar existing feature and copy its structure.
- Signals/slots: `src/keeshare/ShareObserver.cpp` (Database signals such as `groupAdded`, `modified`).
- DB open/lock lifecycle: `src/gui/DatabaseTabWidget.*`, `src/gui/DatabaseWidget.*`.
- Reader error handling: `src/format/KdbxReader.cpp`, `Kdbx4Reader.cpp`.
- New CLI command: mirror an existing one in `src/cli/` and register it in `src/cli/CMakeLists.txt` and `Command.cpp`; add tests in `tests/TestCli.cpp`.
- New source files must be added to the relevant `CMakeLists.txt` (usually `src/CMakeLists.txt`).

## Build

Dependencies are described in [INSTALL.md](INSTALL.md); `vcpkg.json` is used for Windows. Prefer out-of-source builds.

```sh
mkdir build && cd build
cmake -DWITH_TESTS=ON -DWITH_GUI_TESTS=ON -DCMAKE_BUILD_TYPE=Debug ..
cmake --build . -j$(nproc)
```

Useful options (see top of `CMakeLists.txt`): `WITH_TESTS`, `WITH_GUI_TESTS`, `WITH_ASAN`, `WITH_COVERAGE`, `KPXC_MINIMAL`, `KPXC_FEATURE_BROWSER`, `KPXC_FEATURE_SSHAGENT`, `KPXC_FEATURE_FDOSECRETS`, `KPXC_FEATURE_NETWORK`, `KPXC_FEATURE_UPDATES`, `KPXC_FEATURE_DOCS`.
Code guarded by feature options must still compile when the feature is disabled.

## Test

```sh
ctest -j$(nproc) --output-on-failure   # all tests, from the build dir
ctest -R testgroup -V                  # a single test
```

- Tests are registered with `add_unit_test(NAME ... SOURCES ...)` in `tests/CMakeLists.txt`.
- Add tests to the existing `tests/Test*.cpp` file for the area you change; use QTest (`QVERIFY`, `QCOMPARE`, `_data()` functions).
- GUI tests need `-DWITH_GUI_TESTS=ON` and a display (use `QT_QPA_PLATFORM=offscreen` or `xvfb-run` headless).
- Bug fixes should include a test that fails without the fix.

## Style and conventions

- Format with clang-format (`.clang-format`): `cmake --build . --target format`. 4-space indent for C++, 2 for `.ui`.
- Names are `lowerCamelCase` for variables/functions; classes `UpperCamelCase`. Use `m_` prefix for members (follow existing files).
- Include order: own header, then application headers (`"core/..."`), then Qt/system headers.
- Use Qt types and idioms (`QString`, `QObject` parent ownership, signals/slots with function-pointer `connect`); wrap user-visible strings in `tr()`.
- Every source file begins with the GPL license header; copy it from a neighboring file.
- Comment only where intent is non-obvious.
- Avoid editing `.ui` files wholesale; keep UI edits minimal.
- Translations: don't hand-edit `share/translations/*.ts` other than the English source. Update sources with `python ./release-tool.py i18n lupdate` when strings change.
- Commits: imperative present tense, first line ≤ 72 chars, reference issues. Base branches on `develop` (`feature/<name>`, `fix/<name>`).
- Update `CHANGELOG.md` only when maintainers ask; user-facing docs live in `docs/`.
- PRs must follow [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md) (description, testing strategy, type of change) and **must disclose** if generative AI wrote most of the code.

## Security

Full policy: [SECURITY.md](SECURITY.md). Never open public issues/PRs describing an unpatched vulnerability; report privately via GitHub Security Advisory or team@keepassxc.org.

### Handle with care

- `src/crypto/`, `src/format/`, `src/keys/`, and secure-memory code: no algorithm, parameter, or serialization changes without a narrowly scoped rationale, tests, and maintainer review.
- Never log, print, or persist secrets (passwords, keys, TOTP seeds, decrypted data). Don't put them in tests, fixtures, or screenshots; use throwaway test data.
- Keep sensitive data in the project's secure-memory types where existing code does; clear buffers when done.
- Treat all external input as untrusted: database files, key files, import files, CLI args, browser-extension and SSH-agent/Secret Service messages, URLs, and network responses. Validate sizes and types, and fail closed.
- Don't add network access, telemetry, or new dependencies casually. Network code belongs behind `KPXC_FEATURE_NETWORK`.
- Don't weaken sanitizer, hardening, or compiler-warning settings.

### In scope (genuine vulnerabilities)

- Unauthorized access to sensitive user data (passwords, keys, database contents), including leakage via logs, clipboard, temp files, swap/core dumps, or IPC.
- Remote code execution or privilege escalation.
- Bypassing authentication, database locking, or encryption.
- Broken or improperly implemented cryptography (weak/incorrect KDF, cipher, IV/nonce reuse, key handling errors).
- Memory-safety bugs in KeePassXC code reachable from untrusted input (e.g., malformed KDBX/key/import files).
- Flaws in browser integration, SSH agent, or Secret Service that expose data to unauthorized clients.

### Out of scope (not security vulnerabilities)

- Issues requiring local modification of the application (DLL injection, patched binaries, altered code).
- Crashes or misbehavior during normal use (file as ordinary bugs).
- Vulnerabilities in third-party modules that are not exploitable through KeePassXC code (report upstream; notify us if KeePassXC is affected).
- Attacks that require an already-compromised host or unlocked session with attacker control (e.g., malware reading process memory of an unlocked database), unless they defeat a documented protection.

When uncertain whether something is in scope, treat it as sensitive, don't disclose it publicly, and flag it for maintainers.

## Before finishing

1. Build with the options affected by your change.
2. Run `format`, relevant tests (`ctest -R ...`), and translation update if strings changed.
3. Confirm no secrets or unrelated files are included, then open a PR from a `feature/` or `fix/` branch against `develop`.
