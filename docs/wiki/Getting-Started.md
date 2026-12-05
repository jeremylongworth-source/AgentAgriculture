# Getting Started

## Load the skills manually

1. Choose a job from the [Workflow Guide](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Workflow-Guide).
2. Open its composition guide and read the listed skill files in order.
3. Give your agent the selected instructions and required references, plus the
   inputs specified by the guide. Keep source identifiers and unknown values
   visible in the output.

## Try a bilingual reconciliation

Compare the [English](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/examples/records-to-review/en.md) and [French](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/examples/records-to-review/fr.md) invented records. Walk through which entries were included, which were left out, and why the reviewed subtotal is different from the raw total. Keep unresolved records in the handoff.

Use the current source entry point described in the repository README. The walkthroughs show historical example data; the repository record engine is 0.1.0a3.

## Run the crop example

From the repository root, use PowerShell on Windows x64 with CPython 3.14.3.
The dependency command uses a package index unless you supply matching offline
wheels.

```powershell
python -m venv .venv
.venv/Scripts/python.exe -m pip install --require-hashes -r requirements-validation.lock
.venv/Scripts/python.exe -X utf8 scripts/run_farm_workflow.py --context tests/fixtures/ecosystem/context/crop-en.json --input examples/ecosystem/crop-en.json
```

This example uses invented observations. For record reconciliation, follow the
[English walkthrough](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/examples/records-to-review/en.md) or
[French walkthrough](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/examples/records-to-review/fr.md) with the
[current CLI instructions](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/docs/workflows/local-pipeline.md).

To see the French version, repeat the helper command with
`tests/fixtures/ecosystem/context/crop-fr.json` and `examples/ecosystem/crop-fr.json`.
Both examples produce a local draft with gaps for human review. Compare the
observation identifiers and states across the two outputs.

To inspect which composition the context selects before running a helper, see
[Routing and states](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Routing-and-States).
