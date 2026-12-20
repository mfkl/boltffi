# Agent notes: C# callback proxy invokers

Branch `agent/csharp-callback-invokers`, pushed to the fork `mfkl/boltffi` at Martin's request.
Upstream `boltffi/boltffi` does not accept PRs from autonomous agents (see `AI_POLICY.md`), so
nothing here was proposed upstream. Drop this file before sending the change upstream yourself.

## Change

A C# proxy for a Rust-implemented callback trait called
`Marshal.GetDelegateForFunctionPointer` on every method call, and once each for clone and free.
Every proxy also copied the vtable with `PtrToStructure` when it was created.

Now each callback bridge has an `Invokers` class that builds the delegates for a vtable once.
It caches them in a `ConcurrentDictionary` keyed by the vtable pointer, and proxies call through
the cached delegates.

## Decisions

- **Why caching by vtable address is safe:** the vtable is a Rust `static` (one per callback
  trait, `boltffi_macros/src/expansion/wrapper/callback.rs:234`) or the table the C# bridge
  allocates once with `AllocHGlobal` and never frees. Each address lives for the whole process
  and always maps to the same contents. There are only a few per trait, so the cache stays small.
- **Delegates were kept, not replaced with `delegate* unmanaged` function pointers.** Delegates
  keep the existing marshalling semantics, such as `MarshalAs(I1)` bool returns. Async proxy
  methods also pass completion delegates as arguments, which a function pointer can't take
  without further changes. Function pointers would be a larger follow-up.
- **Out of scope:** the reverse direction, where Rust calls C#-implemented callbacks through
  `GetFunctionPointerForDelegate`, is a separate finding and was not changed.

## Verification

- `cargo test -p boltffi_backend`: 537 passed. This was run without `dotnet`, so the tests that
  compile generated C# were skipped.
- `cargo test -p boltffi_backend --test csharp` with the .NET 10.0.405 SDK installed in the
  container: 16 passed. This includes the `dotnet build` of the generated code.
- `examples/platforms/csharp/test-demo.sh`: all tests passed. The container has no clang, so I
  ran it with `CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER=gcc`; without it, `pack csharp` stops
  with "clang not found in PATH for JVM desktop linking".
- `cargo fmt --check` and `cargo clippy -p boltffi_backend --all-targets` are clean.

## Benchmark

This is a standalone console app, not a committed harness. It uses a release pack of
`examples/demo` and calls `MakeIncrementingCallback(1).OnValue(i)` directly from C#: 5M calls per
rep, median of 7 reps, two rounds, .NET 10 on Linux x86_64.

| | median ns/call | allocated/call |
|---|---:|---:|
| before | 103.8 / 114.6 | 64 B |
| after | 24.4 / 25.5 | 0 B |

The existing `dotnet-bench` callback case measures the other direction (Rust calling C#), so it
does not cover this path.

## Push and authorship

- The first push failed with a 403. git authenticates as `testsrc-agent[bot]` (from
  `~/.gitconfig`), and `mfkl-agent` only had read access to the fork.
- Martin then gave `mfkl-agent` write access. The branch was pushed with `mfkl-agent`'s `gh`
  credential, set for that one command only; the global git config is unchanged.
- At Martin's request, the commit is authored and committed as
  `Martin Finkel <me@martinfinkel.com>`, the identity on his public GitHub commits.
