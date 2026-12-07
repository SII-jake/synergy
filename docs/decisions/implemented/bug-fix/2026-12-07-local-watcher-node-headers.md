# Decision Record: Build development watchers with verified Node headers

Status: implemented

## Problem

Linux `bun dev prepare` invoked the watcher builder's Docker path even for a native-architecture glibc target. A checkout with a working host C++ toolchain therefore failed when the developer could not access `/var/run/docker.sock`. The existing `--local` escape required the caller to select it and otherwise assumed headers already existed at `/usr/local/include/node`, so it did not make a fresh source checkout self-preparing. The native loading tests could also pass against a previously built artifact without exercising this preparation path.

## Decision

The [development orchestrator](../../../../script/dev.ts) explicitly requests a local watcher build for native Linux preparation. The [watcher builder](../../../../packages/local-runtime/script/build-watcher.ts) uses the pinned Node.js 22.23.2 headers from the official release archive and checks them against the digest in the [official SHASUMS256 file](https://nodejs.org/dist/v22.23.2/SHASUMS256.txt). A verified archive is cached under the package's ignored artifacts directory through a temporary-file rename; each compilation extracts it into that build's temporary directory and checks for `node_api.h`.

An explicit `--headers` directory remains an override. Its path and header contents participate in build identity, while automatic builds use the verified archive digest. Local and Docker modes have distinct build identities so a development artifact cannot satisfy a pinned-image release build. Local automatic-header receipts record the archive digest. Cross-architecture, musl and ordinary release invocations retain their pinned Docker images and dynamic C++ runtime linkage from the [shared-runtime decision](2026-09-12-linux-watcher-shared-cpp-runtime.md).

The [native regression suite](../../../../test/script/watcher-native.test.ts) copies the minimal builder into a disposable package, makes `docker` fail unconditionally, and requires a real local build with the pinned header digest in its receipt. Isolation prevents this test from replacing a release asset in helper CI. The existing suite continues to verify ONNX coexistence and signal recovery for the staged binding.

## Alternatives considered

**Require Docker socket access for source development.** Rejected because Linux group or socket permission changes expand host privileges solely to compile a native-architecture addon that the installed C++ toolchain can build directly.

**Try Docker and silently fall back to the host.** Rejected because the selected compiler and ABI baseline would depend on local Docker availability, while release configuration errors could be hidden. Development and release callers now select their intended toolchain explicitly.

**Use whichever Node headers are installed on the host by default.** Rejected because unversioned headers make build provenance and cache invalidation depend on mutable system state. The explicit `--headers` override is retained for deliberate toolchain control.

**Use Parcel's published binary.** Rejected because it lacks Synergy's reviewed EINTR recovery patch and patch marker.

## Consequences

Native glibc source preparation no longer needs a Docker daemon. It needs `g++`, `patch`, `tar`, and network access to `nodejs.org` when the approximately 10 MB header archive is not cached. The measured cold local build takes about 23 seconds on the development machine; subsequent unchanged builds reuse the verified artifact. Docker-based glibc and musl release coverage remains required, and the local integration test adds one real compilation per selected native test run rather than relying on a mocked compiler.
