<p align="center">
  <img src="assets/logo.svg" alt="PADAGONIA logo" width="180">
</p>

<h1 align="center">PADAGONIA</h1>

<p align="center">
  <strong>P</strong>arallelisation <strong>A</strong>ccessible <strong>D</strong>atabase <strong>A</strong>dvance <strong>G</strong>enerative <strong>O</strong>ntology <strong>N</strong>etworked <strong>I</strong>nformation <strong>A</strong>rchitecture
</p>

<p align="center">
  A compact Rust graph store with ontology-aware vocabulary, append-only values, and explicit provenance
  designed for autonomous AI agents.
</p>

<p align="center">
  🌸 <a href="docs/index.html">Browse the PADAGONIA website source</a> 🌸
</p>

## Try a small local graph

Run these from the repository checkout with a supported Rust toolchain. The first command generates **synthetic** data; the second verifies that Padagonia can reopen it.

```sh
cargo run -- ingest --nodes 100 --edges 300 --seed 1 --out /tmp/padagonia-demo.pad
cargo run -- load --in /tmp/padagonia-demo.pad
cargo run -- bfs --in /tmp/padagonia-demo.pad --start 0 --depth 2
```

For authored data, start with the [HTTP contract](docs/openapi.json) and [operations guide](docs/operations.md). See [what is and is not guaranteed](docs/sota-assessment.md) before using this as a production datastore.

## Features

- Interned ontology (labels, relations, property keys) for compact storage.
- Immutable nodes/edges annotated with agent provenance and confidence.
- Parallel-encodable/decodable binary blocks keyed by semantic cluster.
- Basic traversal, filtering, and BFS query APIs.
- Native HNSW approximate nearest-neighbor search over embeddings.
- JSON/JSONL/CSV projections.
- Crash-safe atomic graph replacement plus validated snapshot and restore commands.
- A persisted HTTP API with structured errors, correlation IDs, authentication,
  request/operation limits, rate control, timeouts, metrics, and OpenAPI 3.1.
- Deterministic synthetic benchmarks against NetworkX, SQLite, numpy, and hnswlib.

## Software decomposition contract

The `software_ontology` library module exposes the independently versioned
`SoftwareOntology`, `ComponentGraph`, `RelationshipSet`, and
`DecompositionConfidence` contract consumed by Amber. It models applications,
repositories, packages, modules, interfaces, implementations, generated
artifacts, adapters, tests, and build/runtime components, along with containment,
dependency, implementation, wrapping, derivation, call, generation, adaptation,
embedding, duplication, and interface relationships. Boundary metadata and
confidence determine whether recursive descent is structurally meaningful;
Padagonia does not assign licensing acceptability or transformation strategy.

### Amber hand-off

Export the ontology and component graph as the versioned
`padagonia.software-ontology/v1` contract. Amber uses boundary metadata and
decomposition confidence to decide where recursive analysis should stop, then
stores selected strategies and provenance requirements separately. This keeps
Padagonia's structural authority independent from lwoodz's licensing
observations and Amber's strategic recommendations.

## Build & Test

```bash
cargo test
cargo clippy --all-targets -- -D warnings
cargo deny check
```

> **Kaptaind fallback:** The repo is configured for `kaptaind` auto-versioning
> and push. If the daemon is unavailable or its analysis decides not to bump,
> fall back to manual `git commit` / `git push` and keep `Cargo.toml` and
> `Cargo.lock` in sync with the `VERSION` file.

## CLI

```bash
# Generate a graph and write it to a PADAGONIA file
cargo run -- ingest --nodes 1000 --edges 5000 --seed 1 --out /tmp/test.pad

# Load and report statistics
cargo run -- load --in /tmp/test.pad

# Create and verify a snapshot; restore only with explicit replacement consent
cargo run -- snapshot --in /tmp/test.pad --out /tmp/backups/test.pad
cargo run -- restore --in /tmp/backups/test.pad --out /tmp/test.pad --force

# BFS from node 0 to depth 4, optionally filtering by relation
cargo run -- bfs --in /tmp/test.pad --start 0 --depth 4
cargo run -- bfs --in /tmp/test.pad --start 0 --depth 2 --relation works_for

# Export to JSON
cargo run -- to-json --in /tmp/test.pad --out /tmp/test.json

# Run internal benchmark and write target/padagonia_bench_summary.json
cargo run -- bench --nodes 100000 --edges 500000

# Run vector-search benchmark and write target/padagonia_hnsw_summary.json
cargo run --release -- bench-vectors --nodes 100000 --dim 128 --k 10 --ef 50

# Query nearest neighbours from a PADAGONIA file
cargo run --release -- vector-search --in /tmp/test.pad --k 10 --ef 50

# Start the HTTP server (see padagonia.toml.example for configuration)
cargo run -- server --config padagonia.toml.example
```

The server refuses short or blank credentials. Set the production key through
`PADAGONIA__SERVER__API_KEY`. See the checked-in [OpenAPI contract](docs/openapi.json),
[operations guide](docs/operations.md), [threat model](docs/threat-model.md), and
[design principles](docs/design-principles.md).

## Benchmarks

Criterion benchmarks:

```bash
cargo bench
```

Python competitor harness:

```bash
python3 bench/competitors/generate_workload.py 100000 500000 42 bench/competitors
python3 bench/competitors/generate_vectors.py 100000 128 123 bench/competitors
python3 bench/competitors/benchmark_networkx.py bench/competitors
python3 bench/competitors/benchmark_sqlite.py bench/competitors
python3 bench/competitors/benchmark_hnsw.py bench/competitors
python3 bench/competitors/plot_report.py
```

The report is written to `BENCHMARK_REPORT.md`.

## Architecture

```
src/
  id.rs          # newtyped identifiers
  ontology.rs    # StringTable interning
  value.rs       # Scalar property values
  provenance.rs  # agent/model/confidence/cost/timestamp/evidence
  node.rs        # Node struct
  edge.rs        # Edge struct
  fact.rs        # FactSubject enum
  store.rs       # in-memory Store with indexes + save/load
  storage.rs     # binary block format + file header
  query.rs       # QueryEngine traversal/filter API
  projection.rs  # adjacency/JSON/CSV export
  hnsw.rs        # native approximate nearest-neighbor index
  bench_support.rs # deterministic synthetic workload
```

### Storage format

- File header: magic `PADAGON\n`, version 2, global `StringTable`, block count.
- Blocks: one per `LabelId` for nodes and one per `RelationId` for edges.
- Each block stores its `BlockKind`, MessagePack-encoded payload, and a CRC32 checksum.
- Save encodes blocks in parallel with `rayon`; load validates checksums and decodes blocks in parallel.
- Storage compatibility rules are documented in [docs/storage-compatibility.md](docs/storage-compatibility.md).

"Ontology-aware" means PADAGONIA interns and indexes a shared vocabulary. It
does not yet claim ontology reasoning, cryptographic immutability, verified
identity/provenance, adversarial tenant isolation, replication, or consensus.
The exact maturity gaps and priorities are maintained in
[docs/sota-assessment.md](docs/sota-assessment.md).

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for
guidelines, and read our [Code of Conduct](CODE_OF_CONDUCT.md) before
participating.

To report security issues privately, see [SECURITY.md](SECURITY.md).

## License

PADAGONIA is licensed under either of the following, at your option:

- [Apache License, Version 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in PADAGONIA by you, as defined in the Apache-2.0 license, is
licensed as above without any additional terms or conditions.
