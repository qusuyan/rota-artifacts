# Rota artifact

Code and analysis scripts for the paper *Incentivizing Intra-Block Parallelism
with Per-Worker Gas Limit*. This repository pins four repositories as
submodules; clone it with `git clone --recurse-submodules`. The
`Avax-pEVM`, `libevm` and `avax-log-processing` pins are commits on each
fork's `artifact-cleanup` branch. Section numbers refer to the paper.
`paper-full.pdf` is the extended version of the paper, with the appendices
(the block-building algorithm and the correctness proofs).

| Submodule | What it is | Paper |
|---|---|---|
| `Avax-pEVM` | AvalancheGo with Coreth grafted in (`graft/coreth`), extended with the parallel executors (OCC, RapidLane, Rota-OCC, Rota-BlockSTM, Rota-Prebuilt), the per-worker and block-level block builders (`tests/repack`), the synthetic benchmark (`tests/microbench`), the block re-execution harness (`tests/reexecute`) and the plotting scripts (`scripts/analysis`). Start with its `ARTIFACT.md`. | §5, §6 |
| `libevm` | A fork of Ava Labs' libevm (go-ethereum with extension hooks) with the EVM changes the executors need: the per-worker gas clock (top-level gas tracking, charged early and published in batches), a count of 2,300-gas call stipends, a thread-safe `ParallelReader` with a shared account cache, parallel-execution options in `vm.Config`, and exported state helpers (access list, transient storage, state keys, prefetch). | §5 |
| `firewood` | Upstream Firewood, Ava Labs' authenticated storage engine, at commit `5406b68` (v0.3.0 plus three upstream commits), unmodified. Avax-pEVM links its FFI library through cgo. | §3.1, §6 |
| `avax-log-processing` | The §3 workload study: the scripts behind Figs. 1–7 and Table 2, which analyze instrumented execution logs of Avalanche C-Chain blocks 67M–69M. See its `README.md`. | §3 |

## Build

`Avax-pEVM/go.mod` replaces `github.com/ava-labs/libevm` with `../libevm` and
`github.com/ava-labs/firewood-go-ethhash/ffi` with `../firewood/ffi`, so the
submodules must stay side by side. Build Firewood's FFI library first, then run
Go commands from `Avax-pEVM` with Go 1.25.8:

    (cd firewood && cargo build --release -p firewood-ffi --features ethhash,logger)
    cd Avax-pEVM
    export GOTOOLCHAIN=go1.25.8 CGO_CFLAGS="-O2 -D__BLST_PORTABLE__"
    go test ./graft/coreth/core/parallel/... ./tests/repack/...

`Avax-pEVM/ARTIFACT.md` lists the toolchain caveats and the script behind each
experiment in §6.

## Not pinned here

The instruction-level gas and latency measurements (the gas-versus-latency
table and figure) come from a profiler on Avax-pEVM's `op-latency-report`
branch, which builds against libevm's `inst-record` branch.
