Prefix: RFC
Next: 5

# Open work
### RFC-4 · P2 · Wire the orphaned registry test module into the build

- **Area:** tests
- **Where:** src/registry_test.rs; src/registry.rs
- **Problem:** src/registry_test.rs has no mod declaration anywhere in the crate since its creation in 8fda8e7, so its scan-config tests and the Linux-only spawn-gating test never compile or run. None of its test names appear in cargo test -- --list output.
- **Recommendation:** Include the module from src/registry.rs with a #[path] declaration mirroring src/config.rs, repair any bitrot in the never-compiled file, and verify the tests run and pass.
- **Fix with:** test-audit
- **Effort:** S

### RFC-1 · P3 · Stabilize registry memo assertion during background builds

- **Area:** tests
- **Where:** tests/registry_completion.rs:135; src/lib.rs:1517
- **Problem:** Under cpu-guard --cores 4 the existing waiting_for_fonts_resolves_no_chain full-suite test failed 1 of 5 times at base cf9f073 and 0 of 5 times in the current tree; it observed one memo entry instead of two. Upstream has since proven the hypothesis in fschutt/rust-fontconfig#32 (commit cfb9eac): the test queues its font job by hand, so wait_for_fonts does not cover it, and a background font insertion clears the chain cache between the two resolutions. The fork still lacks that fix, so the race remains here.
- **Recommendation:** Port the upstream fix: call wait_for_scout after the first no-chain assertion and before request_fonts, without weakening the behavior contract. Then determine the interleaving is gone by repeating the suite until stable.
- **Fix with:** root-cause
- **Effort:** M

### RFC-2 · P3 · Measure representative font candidate selection

- **Area:** benchmarks
- **Where:** src/fallback.rs:234; src/lib.rs:1608
- **Problem:** There is no benchmark for the fork candidate-selection journey, including repeated font table reads, latency, CPU cost, or memory as chain and text sizes grow. No performance regression verdict is possible.
- **Recommendation:** Build a representative candidate-selection workload with a correctness oracle and measure CPU and memory across realistic chain and text sizes before setting budgets.
- **Fix with:** bench-pyramid
- **Effort:** M

### RFC-3 · P3 · Declare the test target phony

- **Area:** tests
- **Where:** Makefile:37; Makefile:92
- **Problem:** A file named test in the working directory makes make test report it up to date and skip the suite. Reproduced using the repository Makefile in a scratch directory containing such a file.
- **Recommendation:** Declare test phony and verify the target still runs when that filename exists.
- **Fix with:** test-audit
- **Effort:** S
