# Dash Callback Extraction

[![Dash example tests](https://github.com/Robxon/dash-callback-extraction/actions/workflows/examples.yml/badge.svg?branch=main)](https://github.com/Robxon/dash-callback-extraction/actions/workflows/examples.yml)

**Extract reusable Python calculations from a Plotly Dash callback, then rebuild the UI from a single `dcc.Store`.**

A callback that returns table rows, a figure and a status message can be hard to test outside the browser. These two workflows guide an AI coding agent through separating those responsibilities while checking the result against the original application.

Each workflow includes a planning prompt, an implementation guide and an independent review. You can try the examples locally without an agent. The workflows themselves require no package installation.

## Choose a starting point

| What you have | Where to start | What you get |
| --- | --- | --- |
| A callback that mixes calculations and UI updates | [A. Calculation extraction](calculation_extraction/README.md) | A callable Python engine and a thin Dash adapter that publishes its result |
| An existing calculation function and the original UI callback | [B. Visualization extraction](visualization_extraction/README.md) | Functions that rebuild each display property from the stored result |
| A complete app you want to split in stages | [Run A, then B](#handoff-from-a-to-b) | A reviewed calculation boundary and a plan for replacing the original UI registration |

**Try a demo first.** [Calculation history](calculation_extraction/example/README.md) uses only the Python standard library. [Weekly orders](visualization_extraction/example/README.md) runs a Dash app with an original and a split implementation. The examples use different data schemas. The April result from the first demo cannot feed the weekly dashboard.

## Before and after extraction

The weekly orders dashboard shows the same table, chart and total in both versions. The split version lets you test the calculation in Python and check each UI property against a saved result.

```mermaid
flowchart TB
    subgraph before["Before"]
        I1["Inputs and state"]
        subgraph callback["One Dash callback"]
            C1["Calculate orders"] --> V1["Build all UI properties"]
        end
        I1 --> C1
        V1 --> U1["Table, chart and total"]
    end
    subgraph after["After"]
        I2["Inputs and state"] --> A["Dash adapter"]
        A -->|calls| P["Python engine"]
        P -->|returns results| A
        A -->|writes| S["dcc.Store"]
        S --> R["Rendering functions"]
        R --> U2["Table, chart and total"]
    end
```

**A** keeps the original calculation order, helper calls and trigger behavior. You can call the engine from a script. **B** reads the published snapshot to reproduce the original UI without rerunning the calculation. It also works with an engine written independently of A.

## Run a workflow with a coding agent

1. **Choose a private workspace.** Clone or download the repository. Open either `calculation_extraction/` or `visualization_extraction/` as the agent's working directory. Every path in the chosen workflow is relative to that directory. Each workflow includes an `input/` directory. The agent creates `output/` during implementation and `review/<run>/` during independent review.
2. **Copy one callback and its context.** For A, start with `input/callbacks.py`. For B, supply both `input/original/callbacks.py` and `input/extracted/engine.py`. Include available helpers, layout and sanitized reference runs. Preserve package structure.
3. **Plan before editing.** Paste the first fenced block from the matching prompt into your agent. Adjust the settings in your message. Check the callback, dependencies, trigger rules, previous results, output mapping and planned tests.
4. **Approve the scope.** Resolve open decisions, then paste the approval block from the same prompt. Use a fresh output directory. Review the generated files, tests and verification report.
5. **Verify independently.** Open a fresh chat in the same workflow directory. Supply the review prompt, approved decisions and file paths. Let the reviewer establish the baseline from the original code before reading the first agent's conclusions.

| Workflow | Plan and approve | Implementation rules | Fresh review |
| --- | --- | --- | --- |
| A | [Calculation prompt](calculation_extraction/PROMPT.md) | [Extraction guide](calculation_extraction/Dash-Callback-Extraction-v3.md) | [Review the engine](calculation_extraction/REVIEW.md) |
| B | [Visualization prompt](visualization_extraction/PROMPT.md) | [Rendering guide](visualization_extraction/RENDERING.md) | [Review the UI](visualization_extraction/REVIEW.md) |

## Handoff from A to B

After reviewing A, copy the following files into B's workspace. The paths in this table start inside the named folders. Adjust them if you chose different output names.

| From `calculation_extraction/` | To `visualization_extraction/` | Purpose |
| --- | --- | --- |
| `input/callbacks.py` | `input/original/callbacks.py` | Reference for the original UI and its branches |
| `output/engine.py` | `input/extracted/engine.py` | Calculation logic and result structure |
| `output/callbacks.py` | `input/extracted/callbacks.py` | Actual store writer, trigger handling and publication rules |
| `output/store_mapping.md` and any `trigger_mapping.md` | `input/evidence/` | Approved field and event mappings |
| Sanitized inputs paired with original outputs | `input/evidence/` | Independent comparison cases |

If you have both `callbacks.py` files, keep them separate and copy their dependencies with them. Without a producer, B can test readers against representative snapshots. Live integration still requires a callback that writes to the store.

### Two independent choices

- **Store format.** A `flat` payload carries results directly. An `events-v1` message can carry a validation error and retain the last good result with its metadata. If the original producer skips a write, a store-only reader cannot display a new message. Agree on any migration before changing consumers. See the [store contract](calculation_extraction/STORE_CONTRACT.md).
- **Rendering strategy.** In `separate` mode, each property has its own callback. In `grouped` mode, one callback returns all properties together. Both use a function per property. Check request sizes, response timing and recovery against the original UI. See the [rendering options](visualization_extraction/README.md).

## Before switching the app

Read `review/<run>/report.md` and resolve every item under **Manual checks required**. A confirmed mismatch means **FAIL**. An open question without a confirmed failure means **INCONCLUSIVE**. **PASS for tested scope** only covers the cases supported by evidence.

For B, compare `property_cases.csv` from both sessions and follow `output/integration.md` in a private test copy. Disable the old registration before enabling its replacement. Check duplicate writers, feedback loops, invalid inputs and recovery. Keep a rollback path.

> **Keep application data private.** Use only material you are authorized to share with your agent. Local ignore rules help prevent accidental commits. They cannot protect tracked files, restrict agent access or transfer local files to remote workspaces. Check `git status` before publishing and keep secrets out of prompts and examples.

## License

Both workflows, their documentation and the examples are available under the [MIT License](LICENSE).
