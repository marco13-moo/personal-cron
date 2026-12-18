# Open-source issue digest — 2026-12-18

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [networkd: link stays stuck in SETUP=configuring after suspend/resume when carrier is preserved, breaking systemd-networkd-wait-online](https://github.com/systemd/systemd/issues/45493) — updated 2026-12-18T14:05:09Z
- [RFE: Allow some customisation of user slice hierarchy](https://github.com/systemd/systemd/issues/35972) — updated 2026-12-18T09:30:25Z
- [sysupdate: UKI installed to a vfat ESP can be 0 bytes after a power loss following a successful update, and a re-run then skips it as "already installed"](https://github.com/systemd/systemd/issues/45507) — updated 2026-12-18T08:06:23Z

## containerd/containerd

- [filters.Parse rejects a valid literal U+FFFD in a quoted value but accepts its escape](https://github.com/containerd/containerd/issues/14796) — updated 2026-12-18T07:43:32Z
- [Implement `aggregated` snapshotter to allow automatically switching snapshotters depending on image types and annotations](https://github.com/containerd/containerd/issues/14714) — updated 2026-12-18T00:28:14Z
- [devmapper: snapshot creation is serialized by the lost+found cleanup mount](https://github.com/containerd/containerd/issues/14773) — updated 2026-12-17T11:01:37Z

## omacom/omarchy

- [linux-omarchy 7.3.8 hangs at early boot (black screen, no output) on Ryzen 5 2400GE, 7.3.6-17 works](https://github.com/omacom/omarchy/issues/23648) — updated 2026-12-18T14:55:51Z
- [Zenbook A16 (UX3607OA/Glymur): internal NVMe caps at ~1.3 GB/s seq read regardless of PCIe link speed (Gen3/4/5), MPS, or SMMU mode](https://github.com/omacom/omarchy/issues/23193) — updated 2026-12-18T14:35:30Z
- [[Bug] Keyring update warnings not filtered with non-English locales](https://github.com/omacom/omarchy/issues/18477) — updated 2026-12-18T14:35:00Z

## microsoft/vscode

- [Allow create_session to set the mode / approval level of the new session (e.g. Autopilot / auto-approve)](https://github.com/microsoft/vscode/issues/341839) — updated 2026-12-18T14:46:54Z
- [Agents view: Prevent mid-turn layout shifts by appending folded accordion items until the agent finishes](https://github.com/microsoft/vscode/issues/354252) — updated 2026-12-18T14:44:44Z
- [Simple Browser drops drive letter in file:// URL on Windows, causing ERR_UNEXPECTED (-9)](https://github.com/microsoft/vscode/issues/354250) — updated 2026-12-18T14:40:17Z

## google/googletest

- [[Bug]: CMake ignores explicit CMAKE_CXX_EXTENSIONS=ON](https://github.com/google/googletest/issues/5215) — updated 2026-12-17T17:06:13Z
- [[Bug] gtest 1.17.0 Cygwin GH Actions CI build all checks fail - only 4 fail locally](https://github.com/google/googletest/issues/5184) — updated 2026-12-17T13:00:09Z
- [::testing::Test::RecordProperty adding child elements instead of testcase attributes in the output XML](https://github.com/google/googletest/issues/2989) — updated 2026-12-16T11:51:25Z

## facebook/react

- [wwjd.wwyd.wdid@gmail.com](https://github.com/react/react/issues/38827) — updated 2026-12-18T13:33:48Z
- [Bug: false "change in the order of Hooks" warning when a component suspends twice via use()](https://github.com/react/react/issues/37655) — updated 2026-12-18T13:06:46Z
- [[react-server] Flight leaks completed-render fetch responses under client-abort load](https://github.com/react/react/issues/37288) — updated 2026-12-18T11:06:56Z

## openai/openai-python

- [Empty OPENAI_BASE_URL prevents fallback to default API endpoint](https://github.com/openai/openai-python/issues/2927) — updated 2026-12-18T12:32:02Z
- [Quote the aiohttp install extra in the README](https://github.com/openai/openai-python/issues/4457) — updated 2026-12-18T11:32:38Z
- [Strict schema conversion does not recurse into prefixItems](https://github.com/openai/openai-python/issues/4455) — updated 2026-12-18T11:29:32Z

## nasa/openmct

- [Optimize virtual scroll for tables, scrolling quickly can show blank state](https://github.com/nasa/openmct/issues/8480) — updated 2026-12-17T21:51:27Z
- [CSV export leaves Condition Set string outputs unescaped](https://github.com/nasa/openmct/issues/8459) — updated 2026-12-17T13:00:06Z
- [Corrupt list-view sort-order storage breaks folder list views](https://github.com/nasa/openmct/issues/8434) — updated 2026-12-16T20:58:03Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [Binomial sampling accepts probabilities outside zero to one](https://github.com/tensorflow/tensorflow/issues/130680) — updated 2026-12-18T11:50:41Z
- [Binomial sampling accepts negative counts and returns a normal tensor](https://github.com/tensorflow/tensorflow/issues/130679) — updated 2026-12-18T11:14:44Z
- [tf.vectorized_map fails or silently corrupts output for BiasAdd and BiasAddGrad with NCW and NCDHW data formats](https://github.com/tensorflow/tensorflow/issues/130741) — updated 2026-12-18T10:11:29Z

## rust-lang/rust

- [ICE: `interpret const eval failure of Unevaluated(..) which is not in required_consts`](https://github.com/rust-lang/rust/issues/141590) — updated 2026-12-18T14:55:04Z
- [Next solver: Exponential compile time and memory on nested async code with outlives-bound on GAT](https://github.com/rust-lang/rust/issues/167818) — updated 2026-12-18T14:24:41Z
- [`env::var` returns a value for a name containing `=` on glibc](https://github.com/rust-lang/rust/issues/167234) — updated 2026-12-18T14:20:08Z

## nodejs/node

- [http2: maxSessionMemory under pressure: session keeps reading and accepts DATA beyond its advertised flow-control window instead of applying backpressure](https://github.com/nodejs/node/issues/68395) — updated 2026-12-18T14:30:06Z
- [zlib: add a native CRC-64/NVME checksum](https://github.com/nodejs/node/issues/68386) — updated 2026-12-18T13:38:46Z
- [`primordials.hardenRegExp()` invalidates prototype-protected regexp fast paths indefinitely](https://github.com/nodejs/node/issues/68339) — updated 2026-12-18T13:15:37Z

## golang/go

- [runtime: freebsd/arm64: sys_umtx_op sign-extends uint32 argument, causing busy loop in futex wait](https://github.com/golang/go/issues/84183) — updated 2026-12-18T14:26:00Z
- [x/tools/internal/refactor/inline: inlining a deferred call captures argument instead of evaluating at defer time](https://github.com/golang/go/issues/84168) — updated 2026-12-18T14:15:35Z
- [cmd/compile: slice stack allocation and rewriteresults miss runtime.deferrangefunc](https://github.com/golang/go/issues/84181) — updated 2026-12-18T14:10:51Z

## llvm/llvm-project

- [llvm-23.1.5 fails to build objfw suite from: https://objfw.nil.im/ on SPARC](https://github.com/llvm/llvm-project/issues/253663) — updated 2026-12-18T14:58:33Z
- [[VectorCombine] failed to fold insertelement with same value into shufflevector](https://github.com/llvm/llvm-project/issues/254140) — updated 2026-12-18T14:58:17Z
- [[AsmParser] Assertion failure in parseInitializesAttr on an integer literal wider than 64 bits](https://github.com/llvm/llvm-project/issues/254144) — updated 2026-12-18T14:52:47Z

## mozilla/gecko-dev

_No qualifying open issues._
