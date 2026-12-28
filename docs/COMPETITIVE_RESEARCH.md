# stratigraph — Competitive Research (2024–2026)

## Executive Summary

Single-snapshot static analyzers (`ruff`, `mypy`, `SonarQube`) excel at spotting syntax, typing, and vulnerability defects inside a single commit, yet they miss **temporal and structural decay**—ancient untouched fossil APIs, cyclic churn fatigue, cross-boundary co-change shear faults, and coupling hubs. Tools that inspect architecture or history—such as **`CodeScene`** (behavioral code analysis SaaS), **`SonarQube`** (quality/debt platform), **`Structurizr` / `LikeC4`** (architecture-as-code diagrams), and **`Git` log scripts**—either require heavy servers/SaaS subscriptions or lack quantitative fatigue/tectonic models. `stratigraph` (`v0.1.2`) fills the **zero-dependency, local Python + Pure Safe Rust temporal-decay analyzer** niche with a built-in `2026-07-28` stdio MCP server.

## Key Research & Ecosystem Findings (Cited)

1. **Software Architecture Erosion Accelerated by AI Agents:** Industry analyses warn that autonomous coding agents can rapidly introduce structural shortcuts and layering drift when lacking global repository history and boundary awareness (<https://www.sonarsource.com/>).
2. **Behavioral Code Analysis & Hotspots (`CodeScene`):** Pioneered combining git commit frequency (churn) with code complexity to surface hotspots and temporal coupling across files (<https://codescene.com/>).
3. **Architecture-as-Code DSLs (`Structurizr` & `LikeC4`):** Modern teams version-control logical architectural layers and C4 diagrams directly alongside source code rather than maintaining stale wiki PDFs (<https://github.com/likec4/likec4>, <https://structurizr.com/>).
4. **Basquin S-N Fatigue & Miner's Rule Adaptation:** Modeling repeated high-stress code edits as cyclic mechanical fatigue (`D = sum(n_i / (C * S_i^-m))`) provides a quantitative threshold (`D >= 1.0`) for prioritizing refactoring before defects cluster.
5. **Cross-Boundary Co-Change Shear Faults:** Measuring the ratio of commits spanning unrelated module boundaries (`cross_commits / total_commits`) exposes hidden architectural coupling invisible to single-file linters.
6. **Zero-Dependency Local JSON & MCP Ergonomics:** Pure JSON I/O and a 4-tool stdio MCP server (`stratigraph-mcp`) let AI coding agents inspect historical hotspots and fossils offline without uploading proprietary git logs to SaaS dashboards.

## Competitor & Adjacent Ecosystem Profiles

### 1. `CodeScene`
- **Stack:** Licensed hosted/on-prem behavioral code analysis platform.
- **Strengths:** Polished UI dashboards, temporal coupling visualizations, team/knowledge-loss analytics, and PR hotspot gating.
- **Weaknesses:** Commercial per-developer licensing, cloud/server deployment footprint, and no zero-dependency Python SDK or `stratigraph-mcp` server.

### 2. `SonarQube` (SonarSource)
- **Stack:** Java server + database + language scanners.
- **Strengths:** Comprehensive static analysis, SAST vulnerability rules, code smells, and enterprise quality gates across 30+ languages.
- **Weaknesses:** Heavy server/DB footprint; focuses on single-snapshot static defects rather than git-history stratigraphy, S-N fatigue, or co-change shear faults.

### 3. `LikeC4` & `Structurizr`
- **Stack:** Architecture-as-code DSLs (`Node.js` / `Java`).
- **Strengths:** Clean version-controlled C4 diagrams, interactive visual exploration, and explicit logical layer modeling.
- **Weaknesses:** Document *intended* architecture rather than mining *historical* git commit churn, fossil age, or coupling elevations.

### 4. Raw `git log` / `git shortlog` Shell Scripts
- **Stack:** Custom POSIX shell / `awk` / Python one-liners.
- **Strengths:** Zero licensing cost and direct access to local git history.
- **Weaknesses:** Unstructured output, no Basquin S-N fatigue or Miner's rule math, no CodeTopo elevation ranking, and no MCP server.

## Competitive Comparison Matrix (8 Dimensions)

| Dimension | `stratigraph` | `CodeScene` | `SonarQube` | `LikeC4` / `Structurizr` | Raw `git log` Scripts |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Runtime Footprint** | Zero deps (Python + Rust) | SaaS / server | Java + DB | Node / Java | POSIX shell |
| **2. Offline Privacy (Zero Egress)** | 100% local | Cloud SaaS (typ.) | On-prem option | 100% local | 100% local |
| **3. Stratigraphy / Fossil Detection** | Native (`HOLOCENE..ARCHEAN`) | Hotspots only | None | None | Manual date math |
| **4. Basquin S-N + Miner's Rule** | Native (`D >= 1.0`) | Churn metric | None | None | None |
| **5. Co-Change Shear Faults** | Native (`tectonics`) | Temporal coupling | None | Static layers | Fragile awk |
| **6. CodeTopo Coupling Peaks** | Native (`fan_in*fan_out+churn`) | Code health score | Complexity | None | None |
| **7. SAST / Syntax / Type Rules** | No (pair w/ linters) | Partial | Gold standard | No | No |
| **8. Built-In Stdio MCP Server** | Native (`2026-07-28`, 4 tools) | Integrations | Integrations | None | None |

## When Competitors Are Strictly Superior

- **Choose `SonarQube`** when you need broad multi-language SAST, vulnerability scanning, and enterprise quality gates across single-snapshot source code.
- **Choose `CodeScene`** when engineering leadership wants hosted visual dashboards, team-knowledge bus-factor maps, and enterprise PR hotspot reporting.
- **Choose `LikeC4` or `Structurizr`** when documenting and presenting interactive C4 architectural diagrams from version-controlled DSLs.
- **Skip `stratigraph`** on brand-new repositories with only 1–5 commits, where temporal history carries no meaningful signal.

## Architectural Deep-Dive: Four Orthogonal Decay Signals

Most engineering teams track only one metric (e.g., raw commit count or cyclomatic complexity). `stratigraph` separates four distinct decay mechanisms:
1. **Stratigraphy (Age + Low Touch):** `ARCHEAN` files (`>365d`, `touch_count <= 2`) hide rotting legacy adapters until an upgrade forces a surprise rewrite.
2. **S-N Fatigue (Cyclic Stress):** Files repeatedly edited under high coupling accumulate Miner's damage `D` until defects cluster at `D >= 1.0`.
3. **Tectonic Shear (Boundary Violation):** Cross-boundary co-change commits expose hidden coupling where changing module A forces editing unrelated module B.
4. **CodeTopo Elevation (Blast Radius):** `(fan_in * fan_out) + churn` highlights structural bottlenecks where every change ripples outward.

## Threat Model & Non-Goals

- **In Scope:** Historical fossil identification, cyclic churn fatigue scoring, cross-boundary co-change shear detection, and coupling bottleneck elevation over JSON commit/cycle/module inputs.
- **Out of Scope:** Syntax/type/vulnerability scanning (`ruff`, `mypy`, SAST), line-level AST dead-code removal, and interactive C4 diagramming.

## Adoption & Integration Checklist

1. Install `stratigraph` (`pip install "git+https://github.com/skupriienko/stratigraph.git"`, zero runtime deps).
2. Optionally compile the Pure Safe Rust parity core (`cargo build --release --manifest-path rust/Cargo.toml`).
3. Export repository history into `commits.json` and run `stratigraph stratigraph --commits-json commits.json`.
4. Detect hidden boundary coupling with `stratigraph tectonics --commits-json commits.json --threshold 0.25`.
5. Score high-churn modules using `stratigraph fatigue --cycles-json cycles.json`.
6. Rank bottleneck hubs with `stratigraph codetopo --modules-json modules.json` and wire `stratigraph-mcp` into your agent config.

## Frequently Asked Architectural Questions

- **Does `stratigraph` replace `ruff`, `mypy`, or `SonarQube`?** No. It analyzes historical git decay and coupling, complementing single-snapshot linters and SAST scanners.
- **What counts as a fossil API?** A file classified in the `ARCHEAN` stratum (`age_days > 365`) with `touch_count <= 2`.
- **When does `predict_sn_fatigue` flag a critical module?** When cumulative Miner's rule damage reaches `D >= 1.0`.
- **Does `stratigraph` require Rust installed?** No. `rust/src/lib.rs` provides a `#![forbid(unsafe_code)]` parity core, while pure Python works standalone.
- **What MCP protocol version is supported?** `stratigraph-mcp` implements stdio JSON-RPC 2.0 (`2026-07-28`) with a 4 MiB frame guard.

## Evidence Notes & Methodology

- Ecosystem comparisons reference public documentation for `CodeScene`, `SonarQube`, `LikeC4`, and `Structurizr`.
- All local formulas (`HOLOCENE..ARCHEAN`, Basquin S-N / Miner's rule, shear ratio, CodeTopo elevation) match `src/stratigraph/engine.py` and `README.md`.
- No speculative defect-reduction percentages or unverified vendor pricing metrics are claimed.

## Stratigraphy, Fatigue & Shear Threshold Reference

- **`HOLOCENE` (`<=30d`)**: Actively modified files typically under recent code review.
- **`PLEISTOCENE` (`31–180d`)**: Moderately fresh modules with stable ownership.
- **`MIOCENE` (`181–365d`)**: Aging modules worth auditing before major dependency upgrades.
- **`ARCHEAN` (`>365d`, `touch_count <= 2`)**: Flagged as **fossil APIs** prone to silent rot.
- **Miner's Rule (`D >= 1.0`)**: Critical cyclic churn fatigue threshold signaling elevated defect risk.
- **Tectonic Shear (`>= threshold`, default `0.25`)**: Ratio of cross-boundary commits exposing hidden coupling.
- **CodeTopo Elevation**: `(fan_in * fan_out) + churn` ranks high-blast-radius coupling hubs.

## Research Limitations & Future Work

- **Sparse History Repositories:** New repositories with fewer than ~10 commits lack meaningful temporal signal.
- **Commit Granularity Bias:** Squash-merged PRs collapse individual edits, affecting raw cycle counts unless calibrated.
- **Cross-Repo Boundaries:** `tectonics` analyzes co-changes within a single git history rather than multi-repo monorepo splits.
- **Static AST Complement:** Pair `stratigraph` with linters, type checkers, and SAST tools for single-snapshot correctness.

## Ecosystem Selection Summary

- **`CodeScene`**: Best for hosted behavioral analytics dashboards and team knowledge-loss maps.
- **`SonarQube`**: Best for multi-language single-snapshot SAST and enterprise quality gates.
- **`LikeC4` / `Structurizr`**: Best for authoring interactive C4 architecture-as-code diagrams.
- **`stratigraph`**: Best zero-dependency Python + Pure Safe Rust CLI/MCP tool for git-history decay.

## Verified Primary Sources (2024–2026)

1. **`CodeScene`** (Behavioral code analysis & temporal coupling) — <https://codescene.com/>
2. **`SonarQube` / SonarSource** (Static analysis & code quality platform) — <https://www.sonarsource.com/>
3. **`likec4/likec4`** (Open-source Architecture-as-Code visualization) — <https://github.com/likec4/likec4>
4. **`Structurizr`** (C4 model Architecture-as-Code tooling) — <https://structurizr.com/>
5. **Miner's Rule / Cumulative Fatigue Damage** (Engineering reference) — <https://en.wikipedia.org/wiki/Fatigue_(material)>
6. **Git Documentation (`git log`)** (Commit history source) — <https://git-scm.com/docs/git-log>

## Related Documentation

- [README.md](../README.md) — Overview, Quickstart, CLI, SDK, and MCP configuration
- [ARCHITECTURE.md](ARCHITECTURE.md) — System topology, module breakdown, and AIAG-VDA FMEA
- [spec.md](spec.md) — Full technical specification
