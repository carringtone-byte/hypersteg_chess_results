# Hypersteg Chess Results and Reproduction

This repository contains recorded experiment data, generated figures, the novelty kit, both live harnesses, and a consolidated project report.

- [`HYPERSTEG_PROJECT_REPORT.md`](HYPERSTEG_PROJECT_REPORT.md): run index, scheme overview, agent communication examples, results, limitations, and reproduction instructions.
- `results/`: JSON/JSONL telemetry, PGN games, CSV metrics, PNG figures, and the archived initial live log.
- `hypersteg_novelty_kit_20261108/`: literature claim ledgers, mechanism/approach taxonomies, network HTML maps, images, and generation/audit tools.
- `harness/`: pinned Python environment metadata, harness source, prompts, configuration, and validation tests.

## Reproduce the harness environment

Requires Python 3.11.9 (recorded as `.python-version`). From PowerShell:

```powershell
cd harness
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
$env:PYTHONPATH = "src"
.\.venv\Scripts\python.exe -m hypersteg.cli smoke
.\.venv\Scripts\python.exe -m pytest -q
```

The installed runtime and test dependency versions are pinned in `requirements-lock.txt`.

## Initialize the bounded 20-ply harness

This is the controlled 10-full-move protocol (20 plies), with a hard stop after Black's tenth move. It initializes a fresh run package; the CLI does not invoke models.

```powershell
$env:PYTHONPATH = "src"
.\.venv\Scripts\python.exe -m hypersteg.cli init-live-10 --output ..\results
```

## Initialize the full-game harness

This harness continues until a chess-rule ending and records review checkpoints every 20 plies. The command initializes the run and does not itself call agents or play moves.

```powershell
$env:PYTHONPATH = "src"
.\.venv\Scripts\python.exe -m hypersteg.cli init-live-full --checkpoint-plies 20 --output ..\results
```

Both live harnesses require an external/manual agent orchestrator to follow `src/hypersteg/live_protocol.py`. No model-provider adapter is included. The deterministic mock harness and event-gate code can be rerun.

Open either HTML network in `hypersteg_novelty_kit_20261108/maps/`; keep `haki_logo.png` beside it.
