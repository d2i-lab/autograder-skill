---
name: gradescope-autograder
description: Generate Gradescope autograder scaffolding (setup.sh, run_autograder, package and submit scripts) for a project that already has an evaluation script.
argument-hint: "[eval-script] [student-file]"
disable-model-invocation: true
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
---

# Gradescope Autograder Generator

Generate a complete `autograder/` directory with all files needed for Gradescope automated grading.

## Arguments

- `$0` — path to the evaluation script (e.g. `eval.py`)
- `$1` — the file students submit (e.g. `starter.py`)

If no arguments are provided, search the repo for evaluation scripts and student submission files.

## Steps

1. **Read the evaluation script** (`$0`) to understand:
   - How grading works (thresholds, rubric, point allocation)
   - What databases/datasets are used
   - What dependencies are required
   - How the student solution is loaded and invoked
   - What timeout and configuration constants exist

2. **Read the student file** (`$1`) to understand:
   - What function(s) the student implements
   - What imports are needed at runtime

3. **Read requirements.txt** (or equivalent) for dependencies.

4. **Read .env.example or .env** for any API credentials the autograder needs at runtime.

5. **Create `autograder/` directory** with these files:

### `score_allocation.json`
Map each test point to its score. Derive test names and point values from the evaluation script's grading config. Example structure:
```json
{
  "database_name": {
    "test_name_1": 5,
    "test_name_2": 5
  }
}
```

### `setup.sh`
```bash
#!/usr/bin/env bash
set -euo pipefail
apt-get update -y
apt-get install -y python3 python3-pip
pip3 install <dependencies from requirements.txt>
```

### `run_autograder`
A Python (or bash) script that:
- Copies student files from `/autograder/submission/` into `/autograder/source/`
- Imports and runs the evaluation logic from the evaluation script
- Reads `score_allocation.json` for point values
- Produces `/autograder/results/results.json` in Gradescope format:
```json
{
  "tests": [
    {
      "name": "Test name",
      "score": <earned>,
      "max_score": <possible>,
      "output": "Human-readable result",
      "visibility": "after_published"
    }
  ]
}
```
- Wraps each database/dataset evaluation in try/except so one failure does not block others

### `package_autograder.sh`
Script that zips everything the autograder needs into `autograder.zip` at the repo root:
- `setup.sh`, `run_autograder`, `score_allocation.json`
- The evaluation script and its runtime dependencies (e.g. utility modules)
- `.env` with API credentials (stays server-side on Gradescope)
- All dataset directories (databases, schemas, train/test data)

Use a temp directory and `zip -r` so the zip has flat structure at root level (no nested folder).

### `submit.sh`
Script that zips the student file(s) into `submission.zip` at the repo root:
```bash
#!/usr/bin/env bash
set -euo pipefail
ROOT="$(cd "$(dirname "$0")/.." && pwd)"
cd "$ROOT"
zip submission.zip <student-file>
echo "Created submission.zip"
```

6. **Make all `.sh` files and `run_autograder` executable** with `chmod +x`.

## Gradescope Conventions

- Autograder zip must contain `setup.sh` and `run_autograder` at the root level
- At runtime: source is at `/autograder/source/`, submission at `/autograder/submission/`
- Output must be written to `/autograder/results/results.json`
- Stdout is captured to `/autograder/results/stdout` (instructor-only)
- The Docker base image is Ubuntu with Python 3 available after setup.sh runs

## Constraints

- Do not hardcode scores — read from `score_allocation.json`
- Do not include student test data in the submission zip
- Keep `setup.sh` minimal — only install what is needed
- The `run_autograder` script must handle import errors and missing files gracefully, returning a 0-score result with an error message rather than crashing
