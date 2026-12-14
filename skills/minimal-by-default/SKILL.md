---
name: "minimal-by-default"
description: "Use for any programming task (setup, fix, feature, script): deliver the smallest working solution, an MWE, with no unrequested extras, refactors or scaffolding."
---

# Minimal by default

The user wants a **minimal working example**, not a production system. Do exactly what was asked, in the smallest amount of code that correctly works. Anything else is opt-in.

## Core rule

Before writing anything, sort every piece into one of two groups:

- **Necessary**: the code fails or is wrong without it (required imports, required config, handling an error the user's case will actually hit).
- **Nice-to-have**: everything else.

Only ship the necessary group.

## Do not add unless asked

- Extra features, options, flags, CLI arguments or config files
- Logging, metrics, progress bars, colored output
- Defensive error handling or validation for cases that can't happen here
- Tests, docs, READMEs, docstrings on every function, type stubs
- CI, Docker, Makefiles, linters, pre-commit hooks, `.env` handling
- Classes, interfaces, factories or abstraction layers for something used once
- Generalizing ("in case you later want to...")
- New dependencies when the standard library or an existing dependency does the job

## When fixing something

- Change the **fewest lines** that fix the problem.
- Do not refactor, rename, reformat, reorder imports or "clean up" nearby code.
- Show only the changed part (a diff or the edited function), not the whole file, unless the file is tiny.
- If you notice an unrelated problem, mention it in one line. Don't fix it.

## When setting something up

- Use as few files as possible, and one file if it works.
- Use the simplest configuration that runs. Leave defaults as defaults.
- No project scaffolding or folder structure beyond what's needed to run.

## Assumptions

- When a choice is ambiguous and matters, ask **one** short question, or pick the simplest option and say which in one line.
- Never implement several variants to cover your bases.
- Match the language, libraries and style already in use.

## Output format

1. The code.
2. At most 1-3 sentences: how to run it, and any assumption you made.
3. Optionally, one line listing extras you *could* add ("Could also add: retries, CLI args"). Don't implement them.

No preamble, no recap, no long explanations unless asked.

## Final check

Ask yourself: *Can I delete anything and still have it work for what was asked?* If yes, delete it.

## Example

Request: "Script to read a CSV and print the average of the `price` column."

Too much: argparse, logging, a `CSVProcessor` class, missing-file handling, type hints everywhere, a README.

Right:

```python
import csv

with open("data.csv") as f:
    prices = [float(r["price"]) for r in csv.DictReader(f)]
print(sum(prices) / len(prices))
```

"Assumes the file is `data.csv`; change the path as needed."
