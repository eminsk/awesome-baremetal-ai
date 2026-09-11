# Contributing to Awesome Bare-Metal AI

We welcome contributions from open-source creators and engineers!

## Inclusion Criteria

To be included in the **Awesome Bare-Metal AI** list and leaderboard, projects must satisfy the following guidelines:

1. **Bare-Metal / Native Core:**
   - The core computational engine must be implemented in native languages: **C, C++, Rust, Zig, or Assembly**.
   - Language bindings (e.g. Python, Go, Node.js) are encouraged, but the computation kernel must not rely on heavy runtime VMs or external daemons.
2. **Minimalist Dependencies:**
   - Projects should ideally be **zero-dependency** or single-header/single-binary libraries.
   - Avoid projects requiring multi-gigabyte Docker containers, heavy BLAS packages, or complex background services for basic operations.
3. **Reproducible Benchmarks:**
   - Submissions should include concrete latency, throughput (QPS, tokens/sec, vecs/sec), or binary footprint metrics.
4. **Active Open-Source License:**
   - Must have an OSI-approved open-source license (MIT, Apache 2.0, BSD, CC0, GPL).

---

## Submission Format

Please submit a Pull Request modifying `README.md` following this format:

```markdown
* [**ProjectName**](https://github.com/org/repo) — Concise 1-2 sentence description explaining the architecture, key SIMD/hardware optimizations, benchmark metrics, and supported platforms.
```

If your project introduces a new benchmark or category, consider also submitting an update to the **Leaderboard Table**.

Thank you for building the future of fast, lightweight, edge-first AI!
