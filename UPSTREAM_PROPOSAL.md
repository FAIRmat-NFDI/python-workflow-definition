# Proposal: retain optional function execution metadata

Prepared for discussion with
[pythonworkflow/python-workflow-definition](https://github.com/pythonworkflow/python-workflow-definition).
No upstream pull request has been opened for this proposal.

## Suggested PR title

Preserve optional function outputs and working directories in exported workflows

## Suggested PR description

When a workflow export includes a function's captured result or working directory,
the current model discards these extra fields during validation. Add optional
`output` and `working_directory` fields to function nodes so import/export can
retain this execution context. Recipes that omit them continue to validate.

The fields carry metadata only. They do not change engine execution or define
file discovery rules. Documentation distinguishes a recorded working directory
from an input argument and explains path portability and JSON serialization.
Tests cover existing recipes, scalar and structured results, and a complete
workflow JSON round trip.

This carries forward the small extension used in the FAIRmat fork. A NOMAD parser
imports PWD workflows alongside calculation files and exposes linked calculation
records, connected helper stages, and function provenance. Those downstream
features are outside this PWD proposal.

## Links for communicating the integration

- [Original PWD paper](https://arxiv.org/abs/2505.20366)
- [NOMAD parser](https://github.com/FAIRmat-NFDI/nomad-parser-python-workflow-definition)
- [Parser integration PR, already merged](https://github.com/FAIRmat-NFDI/nomad-parser-python-workflow-definition/pull/17)
- [Reproducibility follow-up](https://github.com/FAIRmat-NFDI/nomad-parser-python-workflow-definition/pull/18)
- [Demo guide, fixtures, and slides](https://github.com/JFRudzinski/nomad-distro-dev/tree/demo/python-workflow-definition/dev_notes/python_workflow_definition_demo)

## Review points

- Agree whether execution metadata belongs on function nodes or in a future
  dedicated execution-record model. This proposal preserves the existing fork's
  representation without introducing a larger execution schema.
- Agree on field names and relative-path conventions. No default directory is
  inferred by this model.
- Decide whether to retain the communication draft in the final upstream PR;
  `UPSTREAM_PROPOSAL.md` is a handoff document for preparing that PR.

## Validation

Run the lightweight model, graph-helper, and pure-Python tests with:

```bash
uv run --python 3.12 --with pytest python -m pytest -q \
  tests/test_models.py tests/test_shared.py tests/test_purepython.py
uv run --python 3.12 --with ruff ruff check src/python_workflow_definition/models.py
uv run --python 3.12 --with black black --check src/python_workflow_definition/models.py
```

The optional engine integrations and notebook workflows require their own
environments and remain part of upstream's CI validation.

Local validation on 3 December 2026: 45 tests passed (22 subtests), including a
repeats with Pydantic 2.7.4 and the minimum supported release, 2.7.0; model Ruff and Black checks
passed. The downstream NOMAD parser's 36 tests passed against the synchronized
fork without implementation changes.
