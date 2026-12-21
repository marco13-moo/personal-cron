# Open-source issue digest — 2026-12-21

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [PID 1 SIGABRT in job_free() (glibc heap corruption, "free(): invalid next size (normal)") -> Freezing execution (v259.9)](https://github.com/systemd/systemd/issues/45550) — updated 2026-12-21T16:08:22Z
- [Suspend-then-hibernate sometimes doesn't start hibernation](https://github.com/systemd/systemd/issues/38193) — updated 2026-12-21T09:31:02Z
- [systemd-creds doesn't support tpm2-public-key-policyref=](https://github.com/systemd/systemd/issues/44090) — updated 2026-12-20T23:49:28Z

## containerd/containerd

- [containerd config default generates unsupported colon-separated config_path for CRI registry hosts](https://github.com/containerd/containerd/issues/12808) — updated 2026-12-21T16:37:08Z
- [filters.Parse rejects a valid literal U+FFFD in a quoted value but accepts its escape](https://github.com/containerd/containerd/issues/14796) — updated 2026-12-21T02:50:42Z
- [containerd-shim-runc-v2: accelerating CPU time growth on long-running nodes with stable workloads](https://github.com/containerd/containerd/issues/13558) — updated 2026-12-21T02:47:35Z

## omacom/omarchy

- [1Password autostart entry lacks --force-device-scale-factor=1, so windows mis-render when text size != 12px (default on XPS 13)](https://github.com/omacom/omarchy/issues/12228) — updated 2026-12-21T17:51:04Z
- [Omavoice AudioDucker can leave apps permanently stuck at 12% volume in WirePlumber](https://github.com/omacom/omarchy/issues/24020) — updated 2026-12-21T17:50:10Z
- [Shell deadlocks after resume + unlock on NVIDIA: main thread in futex wait, QSGRenderThread spinning at 100% after nvidia-drm semsurf fence error](https://github.com/omacom/omarchy/issues/19125) — updated 2026-12-21T17:50:05Z

## microsoft/vscode

- [preview man pages](https://github.com/microsoft/vscode/issues/354496) — updated 2026-12-21T17:53:25Z
- [Copilot approval prompt returns “unavailable” immediately](https://github.com/microsoft/vscode/issues/354495) — updated 2026-12-21T17:42:34Z
- [Ctrl+Tab propagation is not cancelled when in Markdown preview in VS Code for the Web](https://github.com/microsoft/vscode/issues/354494) — updated 2026-12-21T17:32:04Z

## google/googletest

- [[Bug]: EXPECT_FATAL_FAILURE (et al) fail to compile when types have multiple template arguments](https://github.com/google/googletest/issues/4740) — updated 2026-12-19T17:47:05Z
- [[Bug]: CMake ignores explicit CMAKE_CXX_EXTENSIONS=ON](https://github.com/google/googletest/issues/5215) — updated 2026-12-17T17:06:13Z
- [[Bug] gtest 1.17.0 Cygwin GH Actions CI build all checks fail - only 4 fail locally](https://github.com/google/googletest/issues/5184) — updated 2026-12-17T13:00:09Z

## facebook/react

- [[Flight] Cancelled renderToReadableStream never cleans up its taint queue: memory leak, quadratic with experimental_taintUniqueValue](https://github.com/react/react/issues/38881) — updated 2026-12-21T16:08:04Z
- [[Compiler Bug]: React Compiler fails to memoize static calls with mixed dependencies](https://github.com/react/react/issues/38880) — updated 2026-12-21T14:08:24Z
- [Bug: bug](https://github.com/react/react/issues/37671) — updated 2026-12-21T01:12:13Z

## openai/openai-python

- [Quote the aiohttp install extra in the README](https://github.com/openai/openai-python/issues/4457) — updated 2026-12-20T11:24:19Z
- [Use `async with` in the `AsyncOpenAI` quickstart](https://github.com/openai/openai-python/issues/4446) — updated 2026-12-20T11:24:12Z
- [Blocking I/O in the event loop in `AsyncOpenAI.live.connect()` and `realtime.connect()`](https://github.com/openai/openai-python/issues/4507) — updated 2026-12-19T15:05:34Z

## nasa/openmct

- [Telemetry table takes over half a second to open when a provider returns more rows than the size hint](https://github.com/nasa/openmct/issues/8482) — updated 2026-12-20T21:50:53Z
- [Plan views crash when sourceMap names missing data keys](https://github.com/nasa/openmct/issues/8428) — updated 2026-12-19T12:59:40Z
- [Add a "Copy Selected (Tab)" and "Copy Selected (CSV)" right click option for selected rows.](https://github.com/nasa/openmct/issues/8458) — updated 2026-12-19T12:56:38Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [InvalidArgumentError: Can't copy Tensor with type string to device GPU when using StringLookup inside @tf.function(jit_compile=True)](https://github.com/tensorflow/tensorflow/issues/117882) — updated 2026-12-21T16:43:07Z
- [tf.math.erf returns NaN for very large finite float64 inputs instead of saturating to +/-1](https://github.com/tensorflow/tensorflow/issues/124773) — updated 2026-12-21T15:44:39Z
- [tf.keras.layers.MaxPool1D causes CPU floating point exception with invalid pooling window size](https://github.com/tensorflow/tensorflow/issues/125509) — updated 2026-12-21T15:44:25Z

## rust-lang/rust

- [[ICE]: broken MIR (Unsize coercion on Pin<Box<async block>>) in surrealdb-core 4.1.2 on wasm32-unknown-unknown with +atomics](https://github.com/rust-lang/rust/issues/167997) — updated 2026-12-21T17:54:46Z
- [`UdpSocket::recv_from` and `peek_from` read uninitialised memory when `recvfrom` returns no address](https://github.com/rust-lang/rust/issues/167352) — updated 2026-12-21T17:34:33Z
- [Macros with the identifier of a tool name can be re-exported publicly](https://github.com/rust-lang/rust/issues/167780) — updated 2026-12-21T17:18:53Z

## nodejs/node

- [`node --run` on Windows: every `%` in a positional argument reaches the script as `^%`](https://github.com/nodejs/node/issues/68360) — updated 2026-12-21T15:56:57Z
- [SIGILL on a valid instruction in Wasm code called from a worker thread (v26.6.0, macOS arm64)](https://github.com/nodejs/node/issues/67467) — updated 2026-12-21T14:54:07Z
- [Node.js QUIC Team Meeting 2026-12-24](https://github.com/nodejs/node/issues/68379) — updated 2026-12-21T14:46:15Z

## golang/go

- [x/crypto/ssh: ssh client hangs on waitting for the openConfirm message.](https://github.com/golang/go/issues/50604) — updated 2026-12-21T17:45:05Z
- [go/analysis,x/tools/go/packages: identify test-only packages](https://github.com/golang/go/issues/65749) — updated 2026-12-21T17:33:25Z
- [os: error comparison in Root consistency tests](https://github.com/golang/go/issues/83055) — updated 2026-12-21T17:32:24Z

## llvm/llvm-project

- [[llvm-strip][COFF] llvm-strip silently corrupts ICO files, expanding a 4 KB favicon to 771 MiB](https://github.com/llvm/llvm-project/issues/254992) — updated 2026-12-21T17:47:44Z
- [[libc][math] Add roundf80 function for float80 type](https://github.com/llvm/llvm-project/issues/254991) — updated 2026-12-21T17:45:22Z
- [cpp preprocessing yields different results than gcc](https://github.com/llvm/llvm-project/issues/10670) — updated 2026-12-21T17:42:56Z

## mozilla/gecko-dev

_No qualifying open issues._
