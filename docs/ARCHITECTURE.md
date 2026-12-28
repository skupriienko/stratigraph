# stratigraph — Architecture

`stratigraph` (`v0.1.2`) analyzes temporal and structural repository decay from git history using four deterministic models: **geological stratigraphy** (`HOLOCENE`, `PLEISTOCENE`, `MIOCENE`, `ARCHEAN`), **Basquin S-N churn fatigue & Miner's rule** (`D >= 1.0`), **tectonic co-change shear faults**, and **CodeTopo bottleneck elevation** (`fan_in * fan_out + churn`). It ships with zero Python runtime dependencies, a `#![forbid(unsafe_code)]` Rust parity core (`stratigraph_rs`), a 5-subcommand CLI (`stratigraph`), and a 4-tool stdio MCP server (`stratigraph-mcp`, `2026-07-28`).

## System Topology & Dataflow

```text
+-------------------------------------------------------------------------+
|              Caller: Engineer / CI Gate / AI Coding Agent               |
|  `stratigraph stratigraph | fatigue | tectonics | codetopo`             |
|  `stratigraph check-license` | `stratigraph-mcp` (MCP 2026-07-28)       |
+------------------------------------+------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                      src/stratigraph/models.py                          |
|   CommitRecord, FatigueCycle, ModuleCouplingInput                       |
+------------------------------------+------------------------------------+
                                     |
        +----------------------------+----------------------------+
        |                            |                            |
        v                            v                            v
+------------------+      +---------------------+      +------------------+
|  engine.py:      |      |  engine.py:         |      |  engine.py:      |
|  Stratigraphy &  |      |  Fatigue & Shear    |      |  CodeTopo        |
|  Fossils         |      |  - predict_sn_      |      |  - compute_      |
|  - analyze_      |      |    fatigue()        |      |    codetopo()    |
|    stratigraph() |      |  - miner_fatigue_   |      |  - codetopo_     |
|  - classify_     |      |    damage()         |      |    elevation()   |
|    stratum()     |      |  - detect_tectonic_ |      |  (fan_in *       |
|  HOLOCENE..      |      |    faults()         |      |   fan_out)+churn |
|  ARCHEAN         |      |  - tectonic_shear_  |      |                  |
|                  |      |    stress()         |      |                  |
+--------+---------+      +----------+----------+      +--------+---------+
         |                           |                          |
         +-------------+-------------+-------------+------------+
                       |                           |
                       v                           v
             +-----------------------------------------------+
             |  rust/src/lib.rs (`stratigraph_rs`)           |
             |  #![forbid(unsafe_code)] Pure Safe Rust core  |
             |  cli.py (5 cmds) & mcp_server.py (4 tools)    |
             +-----------------------------------------------+
```

## Module Breakdown

### 1. `src/stratigraph/models.py` — Typed Input Records
- **`CommitRecord`**: Holds `commit_hash`, `timestamp_epoch`, and `files: tuple[str, ...]`.
- **`FatigueCycle`**: Holds `module`, `cycles`, and `stress_amplitude`.
- **`ModuleCouplingInput`**: Holds `module`, `fan_in`, `fan_out`, and `churn`.

### 2. `src/stratigraph/engine.py` — Four Geological & Fatigue Models
- **`analyze_stratigraph()` & `classify_stratum()`**: Classifies files into four strata based on age: `HOLOCENE` (`<=30d`), `PLEISTOCENE` (`<=180d`), `MIOCENE` (`<=365d`), and `ARCHEAN` (`>365d`). Flags fossil APIs when `age_days >= fossil_threshold_days` and `touch_count <= 2`.
- **`predict_sn_fatigue()` & `miner_fatigue_damage()`**: Computes Basquin S-N cumulative damage `D = sum(n_i / (C * S_i^-m))`, flagging critical modules when `D >= 1.0`.
- **`detect_tectonic_faults()` & `tectonic_shear_stress()`**: Computes cross-boundary co-change shear ratio `cross_commits / total_commits` and reports fault lines meeting or exceeding `threshold`.
- **`compute_codetopo()` & `codetopo_elevation()`**: Ranks architectural bottleneck peaks by `(fan_in * fan_out) + churn`.

### 3. `rust/src/lib.rs` — Pure Safe Rust Parity Core (`stratigraph_rs`)
- Compiled with `#![forbid(unsafe_code)]` and zero external crates for deterministic parity with Python `engine.py`.

### 4. `src/stratigraph/cli.py` and `src/stratigraph/mcp_server.py`
- **`stratigraph`**: 5 CLI subcommands (`stratigraph`, `fatigue`, `tectonics`, `codetopo`, `check-license`).
- **`stratigraph-mcp`**: Zero-dependency stdio JSON-RPC 2.0 MCP server (`protocolVersion: 2026-07-28`, 4 MiB frame guard) exposing 4 tools.

## Geological Strata Classification

| Stratum | Age Window | Operational Meaning |
| :--- | :--- | :--- |
| **`HOLOCENE`** | `<= 30 days` | Actively evolving code under recent review |
| **`PLEISTOCENE`** | `31 – 180 days` | Stable recent modules with moderate freshness |
| **`MIOCENE`** | `181 – 365 days` | Aging modules approaching review threshold |
| **`ARCHEAN`** | `> 365 days` | Ancient modules; flagged as **fossils** if `touch_count <= 2` |

## CLI Subcommand Surface

| Subcommand | Purpose | Key Flag / Output |
| :--- | :--- | :--- |
| `stratigraph` | Classify file strata & flag fossil APIs | `--commits-json commits.json` |
| `fatigue` | Compute Basquin S-N cumulative damage | `--cycles-json cycles.json` |
| `tectonics` | Detect cross-boundary co-change shear faults | `--threshold 0.25` |
| `codetopo` | Rank coupling bottleneck elevations | `--modules-json modules.json` |
| `check-license` | Verify local license status | Status receipt |

## Failure Modes & Effects Analysis (AIAG-VDA FMEA)

| ID | Failure Mode | Potential Effect | Severity (1-10) | Mitigation |
| :--- | :--- | :--- | :---: | :--- |
| **FM-01** | Brand-new repo (1–5 commits) | Noisy/meaningless temporal signal | 6 | Documented in `When NOT to Use` |
| **FM-02** | High-churn module fractures silently | Production regression cluster | 9 | Basquin S-N + Miner's rule flags `D >= 1.0` |
| **FM-03** | Hidden cross-boundary co-change | Unexpected ripple across modules | 8 | `detect_tectonic_faults()` exposes shear ratios |
| **FM-04** | Unbounded coupling hub grows unchecked | Expensive refactors & slow reviews | 8 | `compute_codetopo()` ranks `(fan_in*fan_out)+churn` |
| **FM-05** | Aged low-touch fossil API rots | Surprise breakage during upgrade | 7 | `ARCHEAN` + `touch_count <= 2` fossil flag |
| **FM-06** | Oversized MCP stdio frame | Memory DoS | 8 | 4 MiB frame guard in `mcp_server.py` |
| **FM-07** | Expecting syntax/SAST coverage | Missed security vulnerabilities | 8 | Explicit non-goal; pair with linters/SAST |

## Verification & Quality Gates

- `pytest -q` (configured in `pyproject.toml`, `testpaths = ["tests"]`).
- `ruff check src tests` (line-length 100, Python 3.11 target).
- `mypy --strict src/stratigraph`.
- `cargo build --release --manifest-path rust/Cargo.toml`.

## Python Package Entrypoints

- `stratigraph = "stratigraph.cli:main"` — CLI entrypoint (`pyproject.toml`).
- `stratigraph-mcp = "stratigraph.mcp_server:main"` — Stdio MCP server entrypoint (`pyproject.toml`).
- `stratigraph = ["py.typed"]` — PEP 561 typed package marker.
- `requires-python = ">=3.11"` with `dependencies = []`.

## Related Documentation

- [README.md](../README.md) — Overview, Quickstart, CLI, SDK, and MCP configuration
- [spec.md](spec.md) — Full technical specification
- [COMPETITIVE_RESEARCH.md](COMPETITIVE_RESEARCH.md) — Ecosystem research, competitor profiles, and primary citations
