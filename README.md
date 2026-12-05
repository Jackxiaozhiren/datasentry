> [!IMPORTANT]
> **Archived — Consolidated into [`Jackxiaozhiren/veristack`](https://github.com/Jackxiaozhiren/veristack)**
> DataSentry has been merged into **Veristack** as the Stage 1 (`Detect & Safe Repair`) core engine, unified with evidence-grounded analysis and conformal certification. Please visit the new repository for active updates, MCP setup, and `uvx veristack demo`.

<!-- mcp-name: io.github.Jackxiaozhiren/datasentry -->

<p align="center">
  <img src="docs/assets/logo.svg" alt="DataSentry" width="128">
</p>

<h1 align="center">DataSentry</h1>

<p align="center">
  <strong>Find bad data before your users do.</strong><br>
  Automatic data-quality discovery, evidence-backed explanations, and safe reversible repair.<br>
  <strong>Local-first. Deterministic by default. AI optional.</strong>
</p>

<p align="center">
  <a href="https://jackxiaozhiren.github.io/datasentry/">Live demo</a> ·
  <a href="#try-it-in-30-seconds">30-second start</a> ·
  <a href="#start-with-your-problem">Use cases</a> ·
  <a href="docs/FAQ.md">FAQ</a> ·
  <a href="https://pypi.org/project/datasentry-ai/">PyPI</a> ·
  <a href="examples/">Examples</a> ·
  <a href="docs/MCP.md">MCP setup</a> ·
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/github/v/release/Jackxiaozhiren/datasentry">
  <img alt="PyPI" src="https://img.shields.io/pypi/v/datasentry-ai">
  <img alt="Python" src="https://img.shields.io/badge/python-3.12%2B-blue">
  <img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Jackxiaozhiren/datasentry/ci.yml?label=CI">
  <img alt="License" src="https://img.shields.io/github/license/Jackxiaozhiren/datasentry">
</p>

<p align="center">
  <img src="docs/demo/quickstart.gif" alt="DataSentry scans dirty data, explains evidence, and starts a safe repair loop" width="780">
</p>

> **中文导读**：DataSentry 会先自动发现数据质量问题，再给出样本、比例、置信度等证据。修复采用 `propose → preview → apply to a copy → verify → rollback` 的保守流程。检测与评分不依赖 LLM，AI 只作为可选辅助，数据可以完全留在本机。

## Try it in 30 seconds

Install the current PyPI release and run the zero-config product tour:

```bash
pip install --upgrade datasentry-ai
datasentry demo
```

`datasentry-demo` is also available as a direct console alias.

The demo generates synthetic dirty data, runs the built-in detectors, exports JSON + HTML reports, applies one safe repair to a copy, re-scans the repaired copy, and prints a rollback command. It needs no dataset, cloud service, API key, or LLM.

```text
synthetic dirty CSV
        ↓
deterministic detectors
        ↓
evidence-backed issues + quality score
        ↓
preview → repaired copy
        ↓
re-scan → verify new/persistent issues
```

Prefer scanning your own data immediately?

```bash
curl -L https://raw.githubusercontent.com/Jackxiaozhiren/datasentry/main/demo-data/orders.csv -o orders.csv
datasentry scan orders.csv
datasentry issues list --severity high
```

Or launch the interactive interfaces:

```bash
datasentry          # terminal UI
datasentry-server   # Web UI + REST API at http://localhost:8000/ui/
```

## Start with your problem

| If you need to... | Start here |
|---|---|
| Find suspicious data before you know every rule | `datasentry scan data.csv` |
| See the full discovery → repair → verify loop | `datasentry demo` |
| Block severe data issues in CI | [`docs/GITHUB_ACTIONS.md`](docs/GITHUB_ACTIONS.md) |
| Add quality gates to dbt / Airflow | [`examples/integrations/`](examples/integrations/) |
| Inspect and repair issues without overwriting the source | [`Safe repair`](#safe-repair-not-blind-mutation) |
| Give AI agents deterministic data-quality tools | [`docs/MCP.md`](docs/MCP.md) |

The default path is intentionally low-commitment: **scan first, inspect evidence, then decide whether a finding deserves a permanent rule or a repair.**

## Why DataSentry exists

Most data-quality tools are excellent once you already know the expectations, checks, or contracts you want to enforce. Real incidents often start one step earlier: **you do not yet know what is wrong.**

DataSentry is built around the complete remediation loop:

```text
Find → Explain → Fix safely → Verify
```

- **Find** — discover common quality problems without writing every rule first.
- **Explain** — attach samples, affected counts/ratios, detector evidence, and confidence.
- **Fix safely** — preview changes and apply repairs to a copy instead of mutating the source.
- **Verify** — re-scan the repaired copy and surface persistent or newly introduced issues.

DataSentry fits best when you are looking at data you do not fully trust yet, want evidence before codifying checks, or need a conservative remediation path. It complements expectation- and contract-driven tools rather than requiring you to replace them.

## What it catches automatically

DataSentry ships with a registry of **deterministic detectors** covering common failure modes such as:

- missing and placeholder values;
- invalid emails, URLs, dates, and encodings;
- duplicate identifiers and uniqueness violations;
- inconsistent categories and cross-field contradictions;
- foreign-key and referential-integrity problems;
- numeric and statistical outliers;
- schema, row-count, score, and issue-distribution drift.

Re-count them from the registry the installed build actually ships:

```bash
datasentry detectors | python3 -c "import json,sys; print(len(json.load(sys.stdin)['detectors']))"
# 39
```

That number is the registry, not what any single file triggers: a detector whose required column types are absent is **skipped**, so the count that actually runs depends on the schema you scan.

Every scan produces an evidence-backed issue list and a six-dimension quality score across completeness, validity, uniqueness, consistency, integrity, and timeliness.

## Safe repair, not blind mutation

```bash
# inspect the highest-severity findings
datasentry issues list --severity high

# propose a repair without changing data
datasentry repair propose <issue_id> --file orders.csv

# preview the exact effect
datasentry repair preview <issue_id> --file orders.csv

# apply to a repaired copy; the original is not overwritten
datasentry repair apply <issue_id> --file orders.csv

# re-scan the repaired copy and detect regressions
datasentry repair verify <run_id>

# inspect or undo the repair
datasentry repair diff <run_id>
datasentry repair rollback <run_id>
```

Repairs are fingerprinted, auditable, and reversible. AI-generated repair proposals remain human-approved state changes.

### Quality gates for CI

```bash
datasentry scan orders.csv --fail-on high
```

For GitHub repositories, reuse DataSentry's maintained `workflow_call` gate instead of duplicating installation and exit-code handling:

```yaml
jobs:
  datasentry:
    uses: Jackxiaozhiren/datasentry/.github/workflows/datasentry-quality-gate.yml@main
    with:
      path: data/orders.csv
      fail_on: high
```

See [`docs/GITHUB_ACTIONS.md`](docs/GITHUB_ACTIONS.md) for inputs, artifacts, security boundaries, and version-pinning guidance.

Reports can be exported as JSON, Markdown, HTML, JUnit, and SARIF. The versioned, machine-readable [JSON report Schema](docs/REPORT_JSON_SCHEMA.md) is included for downstream validation. The GitHub Actions example fails the workflow on severe findings while still uploading an HTML report for review.

## Give AI agents deterministic data-quality tools

DataSentry includes an MCP stdio server:

```bash
datasentry mcp --project /path/to/project
```

MCP-capable clients can scan files, inspect evidence-backed issues, read quality scores and trends, compare drift, validate contracts, manage scheduled jobs, and call DataSentry tools without bypassing the same underlying safety rules used by the CLI and REST API.

Copy-paste setup recipes for **VS Code** and **Claude Desktop** are in [`docs/MCP.md`](docs/MCP.md).
Hosts that declare MCP Apps support also get a read-only report card from `report_export`; see
[`docs/MCP_APPS.md`](docs/MCP_APPS.md) for the negotiation contract and its verification limits.

> **Boundary:** AI may propose; humans approve state-changing repairs.

## Where it fits next to popular data-quality projects

This is a positioning guide, not a winner/loser feature scorecard. These projects solve overlapping but different jobs; check their upstream documentation for current capabilities.

| Project | Core mental model | A strong fit when you want... |
|---|---|---|
| **DataSentry** | discover → explain → repair → verify | automatic issue discovery plus a controlled, reversible remediation loop |
| [Great Expectations](https://github.com/great-expectations/great_expectations) | Expectations / expressive data tests | explicit validation rules, validation results, and generated data-quality documentation |
| [Soda Core](https://github.com/sodadata/soda-core) | data contracts and quality checks | YAML contracts and verification across a broad data stack |
| [Deequ](https://github.com/awslabs/deequ) | “unit tests for data” on Spark | large-scale data verification in Spark-centric environments |
| [ydata-profiling](https://github.com/ydataai/ydata-profiling) | one-line profiling / EDA | fast exploratory profiling and shareable analysis reports |

DataSentry is intentionally not trying to replace a metadata catalog, lineage platform, or every validator. Its focus is narrower: **find bad data, show why it was flagged, and close the repair loop without gambling on the source.**

## Local-first by design

- deterministic detection and scoring run locally;
- DuckDB powers core local execution;
- OpenAI/Ollama assistance is optional;
- PII redaction, encrypted mappings, and LLM audit records are available when AI is enabled;
- the original source file is not overwritten by repair workflows.

## Data sources

- CSV, Parquet, JSONL, XLSX
- DuckDB and SQLite
- PostgreSQL and MySQL
- `s3://`, `gs://`, and `az://` objects
- single files, batches, and globs

## History and drift

Persist scans and compare data over time:

```bash
datasentry drift latest orders
datasentry score
```

Tracked signals include schema changes, row-count movement, quality-score changes, and issue-distribution drift.

## Architecture

```mermaid
flowchart LR
    Sources[Files / DBs / cloud objects] --> DuckDB[Local execution]
    DuckDB --> Detect[Detectors]
    Detect --> Evidence[Evidence fusion]
    Evidence --> Score[6-dimension score]
    Score --> Reports[Reports / history / gates]
    Reports --> CLI[CLI / TUI]
    Reports --> Web[Web / REST]
    Reports --> MCP[MCP]
    Evidence --> Proposal[Repair proposal]
    Proposal --> Preview[Preview]
    Preview --> Apply[Apply to copy]
    Apply --> Verify[Verify by re-scan]
    Verify --> Rollback[Rollback artifact]
    LLM[Optional OpenAI / Ollama] -. proposes .-> Proposal
```

## Reproducible benchmark

```bash
uv sync
uv run python benchmarks/bench_scan.py 1000000 42
```

The benchmark generates synthetic dirty data and measures profiling, detection/fusion/scoring, numeric-outlier detection, JSONL reading, sampling, score drift, and memory high-water marks. See [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md).

## Development

```bash
uv sync
make check          # lint + mypy --strict + tests/coverage
make demo           # exercise the public datasentry demo path
make bench          # benchmark
make build          # distributions
```

## Contributing

Useful contributions include new detectors, connectors, integration examples, reproducible benchmark cases, documentation/translations, minimal bug reproductions, and CLI/TUI/Web usability improvements.

Want a small first contribution? Start with [`good first issue #14`](https://github.com/Jackxiaozhiren/datasentry/issues/14) or [`good first issue #15`](https://github.com/Jackxiaozhiren/datasentry/issues/15).

See [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), [`SECURITY.md`](SECURITY.md), and [`ROADMAP.md`](ROADMAP.md). Small contributions are tracked with **`good first issue`** and **`help wanted`** labels.

## Documentation

- [Project site and live report](https://jackxiaozhiren.github.io/datasentry/)
- [`docs/FAQ.md`](docs/FAQ.md) — evaluation, safety boundaries, and how DataSentry fits alongside other data-quality tools
- [`examples/`](examples/) — scenario-first runnable examples
- [`docs/MCP.md`](docs/MCP.md) — VS Code and Claude Desktop MCP setup
- [`docs/GITHUB_ACTIONS.md`](docs/GITHUB_ACTIONS.md) — reusable GitHub quality gate
- [`examples/integrations/github-actions/`](examples/integrations/github-actions/) — copy-paste CI gate
- [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md) — benchmark policy
- [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) — engineering notes
- [Detect → fix → verify](.growth/blog-3-repair-loop-en.md) / [中文版](.growth/blog-3-repair-loop-zh.md)

## License

Apache-2.0 — see [`LICENSE`](LICENSE).

---

<p align="center">
  If DataSentry helps you catch bad data before it reaches production, consider giving the repository a ⭐.<br>
  It helps other data engineers discover the project.
</p>
