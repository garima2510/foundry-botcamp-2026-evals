# Microsoft Foundry Evaluations Bootcamp

A hands-on lab for evaluating, diagnosing, and improving a **Microsoft Foundry** prompt agent—via the **Foundry Portal**, the **Python SDK**, and optional **GitHub Actions CI/CD**.

## The Use Case: *"Does this customer have to wait until Monday?"*

Two Standard-plan customers contact support on Saturday:
- One wants help changing a dashboard color (**routine** → weekday business hours).
- The other sees an unrecognized sign-in and suspects account compromise (**urgent** → immediate 24/7 on-call help on *all* plans).

Your support agent uses **File Search** over three knowledge-base documents (weekend support policy, billing, and data exports). Even though retrieval returns the right 24/7 urgent exception, a flawed line in the agent's instructions overrides it and tells **both** customers to wait until Monday.

**The goal:** use evaluations and traces to prove the bug is in the instructions (not retrieval), fix that single line, and verify you didn't break routine weekend, billing, or export answers.

## What You'll Practice

- **Build & ground an agent** with a Foundry Toolbox (`File Search` over 3 KB files).
- **Measure quality systematically** using three built-in evaluators (`tool_call_success`, `groundedness`, `similarity`) plus a custom boolean rubric evaluator (`weekend-routing`).
- **Diagnose before editing** by separating invocation errors from judge failures and inspecting traces.
- **Compare agent versions** (`support-before` vs. `support-after`) across an 8-case golden dataset (`W1`–`W4` weekend routing, `B1`–`B2` billing, `E1`–`E2` data exports).
- **Close the loop** by turning a new trace into a 9th regression test (`v3`) and optionally running version comparisons in GitHub Actions.

## Ways to Run This Lab

| Path | Covers | Start Here |
|---|---|---|
| **Foundry Portal (UI)** | Full lab (Steps 1–7) | [weekend-support-demo/README.md](weekend-support-demo/README.md) |
| **Python SDK Notebook** | Custom evaluator, `support-before`, diagnosis, fix, `support-after`, comparison (Steps 4–6) | [weekend-support-demo/run_evals.ipynb](weekend-support-demo/run_evals.ipynb) |
| **GitHub Actions (Optional)** | Manual CI/CD comparison of two saved agent versions (Step 8) | [.github/workflows/foundry-evals.yml](.github/workflows/foundry-evals.yml) |

## Run Steps 4–6 with the Python SDK

After completing Steps 1–3 in the Foundry portal (Toolbox, baseline agent, and dataset):

1. Copy [.env.example](.env.example) to `.env` and fill in your Foundry project values.
2. Sign in to Azure:
   ```bash
   az login
   ```
3. Install dependencies with [`uv`](https://docs.astral.sh/uv/) (Python 3.11+):
   ```bash
   uv sync
   ```
4. Open [weekend-support-demo/run_evals.ipynb](weekend-support-demo/run_evals.ipynb), select the `.venv` kernel, and run the cells top to bottom.

> The [optional GitHub Actions workflow](.github/workflows/foundry-evals.yml) runs only when manually triggered (`workflow_dispatch`), never on pushes or pull requests. It evaluates existing agent versions and does not deploy them.

## Repository Layout

```text
├── README.md                              # Overview & SDK quick start
├── .env.example                           # Environment variable template for the SDK notebook
├── pyproject.toml                         # uv Python dependencies (azure-ai-projects==2.1.0, openai==2.32.0)
├── .github/workflows/
│   ├── foundry-evals.yml                  # Optional manual CI/CD evaluation workflow
│   └── foundry-evals-constraints.txt      # Pinned SDK versions for the GitHub Action
└── weekend-support-demo/
    ├── README.md                          # Step-by-step portal & CI/CD lab guide
    ├── run_evals.ipynb                    # Python SDK notebook for Steps 4–6
    ├── support-golden-v2.jsonl            # 8-row golden dataset (W1–W4, B1–B2, E1–E2)
    ├── support-policy.txt                 # Weekend & 24/7 urgent support policy (KB)
    ├── KB-BIL-003_*.md                    # Billing & refunds KB article
    └── KB-DEX-005_*.md                    # Data export formats & limits KB article
```

## License

Original lab materials are available under the [MIT License](LICENSE). Third-party materials, including any third-party dataset content, retain their original license terms.
