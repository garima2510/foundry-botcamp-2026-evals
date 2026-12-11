# Microsoft Foundry evaluations bootcamp

[Start the portal lab](weekend-support-demo/README.md) with your Foundry project and deployed models. You'll build a support agent, diagnose a policy failure, compare two versions, and turn a trace into a regression test.

## Run Steps 4–6 with the Python SDK

After setting up the Toolbox, baseline agent, and dataset (Steps 1–3) in the Foundry portal, you can run Steps 4–6 programmatically with [weekend-support-demo/run_evals.ipynb](weekend-support-demo/run_evals.ipynb) (create/reuse the custom `weekend-routing` evaluator, run `support-before`, diagnose `W1`/`W2`, create the fixed agent version, run `support-after`, and compare both runs):

1. Copy [.env.example](.env.example) to `.env` and fill in your Foundry project values.
2. Sign in to Azure with `az login`.
3. Install dependencies with [`uv`](https://docs.astral.sh/uv/) (Python 3.11+):
   ```bash
   uv sync
   ```
4. Open [weekend-support-demo/run_evals.ipynb](weekend-support-demo/run_evals.ipynb), select the `.venv` kernel, and run the cells top to bottom.

## Optional GitHub Actions workflow

You can complete the portal lab without GitHub Actions. The [optional evaluation workflow](.github/workflows/foundry-evals.yml) runs only when explicitly triggered, not on pushes or pull requests. It evaluates existing agent versions; it does not deploy them.

## License

Original lab materials are available under the [MIT License](LICENSE). Third-party materials, including any third-party dataset content, retain their original license terms.
