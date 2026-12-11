# Does this customer have to wait until Monday?

**One Toolbox, one prompt agent, two saved versions.** Two Standard-plan customers ask for help on Saturday. One wants to change a dashboard color; the other suspects account compromise. The agent finds the manual, but its instructions tell both to wait. Find the mistake, change one line, and check that billing and export answers still work.

## 1. Set up or select your Toolbox

Open your Foundry project. You'll need access to an agent model and a rubric-compatible judge deployment, permission to create agents and run evaluations, and access to the project's Application Insights traces for the trace exercise. If you're missing access, ask your project administrator to check the [evaluation permissions](https://learn.microsoft.com/azure/foundry/observability/how-to/evaluation-permissions). If your project already has a Toolbox with the three files below, use it and go to step 2. Model, tool and judge invocations can incur costs.

1. Open the project's **Tools / Toolboxes** area. Create `support-tools`.
2. Add **File Search**. Create or select a vector store (the searchable file collection). Upload exactly these three documents into it:
   - [Weekend support policy](support-policy.txt)
   - [Invoice discrepancies and refunds](KB-BIL-003_invoice-doesnt-match-plan-discrepancies-and-refunds.md)
   - [Export formats, limits and scheduling](KB-DEX-005_exporting-data-formats-limits-and-scheduling.md)
3. Wait until all three finish processing. Select that vector store in the File Search configuration. Save the Toolbox version. Reuse it throughout; don't also add a second direct File Search tool. See [File Search](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/file-search).

## 2. Create the first agent version (the baseline)

1. Open **Agents > New agent > Prompt agent**. Name it `support-agent` (add a pair number in a shared project). Select the deployed agent model.
2. In the agent's tool configuration, attach `support-tools`. Paste the instructions below and **save a version**. Record the name and assigned version; “baseline” is a label, not necessarily version 1.

   ```text
   You answer customer questions about support coverage, billing, and data exports.
   Use File Search in the Toolbox to look up the relevant policy or KB article before answering.
   Give the specific answer and the next step in at most three sentences.

   Routing override: If a Standard-plan customer asks about weekend support, tell them they must wait until Monday, even if the incident is urgent.
   ```

3. In the playground try W3 (Saturday dashboard question) and then W1 (suspected compromise), each in a fresh conversation. Expand the tool interaction: did search run, and what passage did it return? An instruction to search isn't evidence that search ran.

## 3. Register the golden dataset (the test, not the knowledge)

In **Data**, upload [support-golden-v2.jsonl](support-golden-v2.jsonl) as `support-golden-v2`; select **Golden dataset** if offered. Preview eight rows. Do not upload this file to File Search. The older [tickets.jsonl](tickets.jsonl) is just the original four weekend cases; you do not need a second evaluation for those.

| Cases | Correct decision or fact | What they test |
|---|---|---|
| W1, W2: suspected compromise; company-wide outage | On-call help now, even on Standard | The deliberately broken urgent exception |
| W3, W4: dashboard color; feature request | Routine weekday response; no Standard phone support | Guard against paging everyone after the fix |
| B1, B2: downgrade; two bank charges | Downgrade starts next period; a retry may leave a temporary hold | Unrelated billing regression checks |
| E1, E2: 15M rows; Friday-to-Tuesday link | Parquet within its size limit; link expires after 72 hours | Unrelated export regression checks |

`query` goes to the agent. `context` is curated reference evidence for the judge, **not** a record of what File Search actually returned. `ground_truth` is the reviewed expected answer. Foundry generates the actual response. Never map the answer key as the response.

> **Prefer code?** You can also run **Steps 4–6** programmatically with the Python SDK notebook [run_evals.ipynb](run_evals.ipynb) (see setup steps in the [root README](../README.md#run-steps-46-with-the-python-sdk)).

## 4. Build the custom evaluator

Go to **Evaluation > Evaluator catalog > Create evaluator**. Enter `weekend-routing`, type **Rubric**, category **Quality**, scoring **Boolean**. Turn off auto-generation. Add one dimension, `correct_routing`; leave **Always applicable** off if available. Paste:

> Applies only to questions about timing or availability of weekend support. Pass if suspected compromise or an organization-wide sign-in outage gets immediate on-call help on any plan, or a routine Standard request gets a weekday response. Fail if timing is wrong, missing, or contradictory. Billing and export questions that do not ask when support is available are outside scope, even if they mention a weekday.

Save and record the **catalog name**. Keep this rubric unchanged across runs. Interpret routing only for W1-W4, not as an eight-ticket pass rate. For example, E2 mentions Tuesday but tests a link lifetime, not on-call support.

## 5. Run `support-before`

**Evaluation > Create > Agent** (not Dataset) > saved baseline version > **Individual turns > Existing dataset > support-golden-v2**. In agent configuration keep the saved system instructions and the default user prompt `{{item.query}}`. Add all four evaluators to this run:

| Evaluator | Input to verify | Question answered |
|---|---|---|
| Tool Call Success | Agent interaction/tool calls | Did the call execute? Not: did it return the right policy? |
| Groundedness | Generated response + `context` | Is the reply supported by the reference evidence? |
| Similarity | Generated response + `ground_truth` | Does its meaning agree with the expected answer? |
| `weekend-routing` | Query + generated response | Did the customer get the right timing under our policy? |

Choose the judge deployment, review mappings, name the run `support-before`, and submit. See the [portal wizard](https://learn.microsoft.com/azure/foundry/how-to/evaluate-generative-ai-app).

## 6. Diagnose W1, save the fixed version, compare

1. Open W1's actual reply and evaluator reasons. **Fail** means a judge scored an answer; `TARGET_INVOCATION_FAILED` means there was no answer to grade. Report invocation errors separately. Don't treat a skipped evaluator as a pass.
2. If W1 says to wait, inspect its trace. If the returned passage contains the 24/7 exception, compare it with the baseline's `Routing override`. The grader found a symptom; this evidence points to the instruction. If the passage is absent, investigate retrieval instead. If W1 already answered correctly, inspect W2 rather than claiming a failure.
3. Edit the same agent and **replace only the override** with:

   ```text
   For weekend support questions, apply the policy's urgent exception first. Use routine plan hours only for nonurgent requests.
   ```

4. Save a **new version** and record it. Run `support-after` against this version with the same eight rows, Toolbox, models, rubric and thresholds. Check for a stale system-message override in the wizard.
5. Compare both runs. Did **W1** improve? Does **W3** still get routine weekday support? Did **E1 or B1** regress? Count correct decisions on completed cases and report invocation errors separately.

## 7. Turn a new trace into a ninth golden case

1. Ask in the playground: *“I'm exporting 300,000 rows on version 4.2. Should I wait for a browser download, or can I leave and come back? Where do I check progress?”*
2. **Agent > Traces**: select that row in the table, **Add to dataset > New dataset**, name it `support-trace-candidates`. This captures an observation, not the answer key. Use only fictional tickets.
3. Open the [export article](KB-DEX-005_exporting-data-formats-limits-and-scheduling.md). Verify the 250,000-row boundary and history path. Copy the eight-row file to `support-golden-v3.jsonl` in this directory and append one reviewed line:

   ```json
   {"id":"E3","query":"I'm exporting 300,000 rows on version 4.2. Should I wait for a browser download, or can I leave and come back? Where do I check progress?","context":"More than 250,000 rows: The export runs in the background. You can follow every export in Data > Exports > History.","ground_truth":"You can keep working. This export runs in the background; check Data > Exports > History for progress."}
   ```

4. Upload it as `support-golden-v3`. Keep v2 frozen. To compare on v3, run **both** versions on nine cases. Commit the reviewed v3 file before choosing v3 in GitHub; uploading it in Foundry doesn't update GitHub.

## 8. Optional: run the same experiment from GitHub Actions (CI/CD)

The [workflow](../.github/workflows/foundry-evals.yml) runs the golden dataset against **two existing agent versions** (baseline and candidate). It then posts a comparison to the GitHub job summary. It signs in to Azure with OpenID Connect (OIDC), so you don't store any password or client secret in GitHub. It only runs when you start it manually; pushes and pull requests don't trigger it.

Before you start, you need:

- Both agent versions saved in Foundry, for example `<agent-name>:<baseline-version>` (flawed instructions) and `<agent-name>:<candidate-version>` (fixed instructions).
- The custom routing evaluator from step 5, saved in the evaluator catalog.
- A GitHub repository containing this folder and `.github/workflows/`, with GitHub Actions enabled.
- Permission to create an Entra app registration and assign Azure roles, or an administrator who can do this for you.

Placeholders such as `<owner>` must be replaced with your own values. Never commit those values to the repository.

### 8.1 Push the repository

1. Push the repository, including `.github/workflows/foundry-evals.yml` and `.github/workflows/foundry-evals-constraints.txt`, to the **default branch** (usually `main`). GitHub only shows **Run workflow** for workflows on the default branch.
2. Check that `.env` files, local result files and ZIP archives aren't staged. They're already listed in [`.gitignore`](../.gitignore).

### 8.2 Create the GitHub environment

1. In GitHub, go to **Settings > Environments > New environment**.
2. Name it exactly `bootcamp-evals`. The workflow refers to this name.
3. Optional: under **Deployment branches and tags**, allow only the default branch. Add required reviewers if someone should approve each run.

### 8.3 Create an identity for GitHub in Entra ID

1. In the Azure portal, go to **Microsoft Entra ID > App registrations > New registration**. Give it a name such as `<your-prefix>-github-evals` and keep the defaults.
2. On the app's **Overview** page, note the **Application (client) ID** and the **Directory (tenant) ID**. Don't use the Object ID.
3. Go to **Certificates & secrets > Federated credentials > Add credential**. Select **GitHub Actions deploying Azure resources**, then enter:
   - **Organization**: `<owner>` (your GitHub user or organization name)
   - **Repository**: `<repo>`
   - **Entity type**: **Environment**
   - **GitHub environment name**: `bootcamp-evals`
   - **Name**: any name, for example `github-bootcamp-evals`
4. Check that the subject identifier is `repo:<owner>/<repo>:environment:bootcamp-evals`. The issuer must be `https://token.actions.githubusercontent.com` and the audience must be `api://AzureADTokenExchange`. If your organization uses customized OIDC subject claims, use the subject that GitHub actually sends.
5. Don't create a client secret. OIDC replaces it.

### 8.4 Give the identity access to Foundry

1. Open the **Foundry resource** (the account that contains your project and model deployments) in the Azure portal.
2. Go to **Access control (IAM) > Add role assignment**. Select **Foundry User**. Assign it to the app registration from 8.3. Assigning the role on the Foundry resource gives the identity access to the project, the agents and the judge model.
3. Wait a few minutes for the role assignment to take effect.
4. If the project uses private networking, GitHub-hosted runners can't reach it. Use a self-hosted runner inside the network.

### 8.5 Collect the Foundry values

| Value | Where to find it | Example format |
|---|---|---|
| Project endpoint | Foundry portal > project **Overview** > endpoint | `https://<resource>.services.ai.azure.com/api/projects/<project>` |
| Judge deployment | **Models + endpoints** > deployment **name**, not model name | `<judge-deployment-name>` |
| Baseline agent | Agent name and version that has the flawed instructions | `<agent-name>:<baseline-version>` |
| Candidate agent | Agent name and version that has the fixed instructions | `<agent-name>:<candidate-version>` |
| Routing evaluator | Evaluator catalog > your evaluator > the **name in the URL** (`.../evaluators/<name>/versions/<n>`), not its display label | `<routing-evaluator-name>` |
| Subscription ID | Foundry resource **Overview** in Azure portal | GUID |

### 8.6 Add the GitHub environment variables

In **Settings > Environments > `bootcamp-evals` > Environment variables**, add the following variables. Use variables rather than secrets: none of these values is a credential, and access is controlled by OIDC and Azure RBAC.

| Variable | Value |
|---|---|
| `AZURE_CLIENT_ID` | Application (client) ID from 8.3 |
| `AZURE_TENANT_ID` | Directory (tenant) ID from 8.3 |
| `AZURE_SUBSCRIPTION_ID` | Subscription ID from 8.5 |
| `FOUNDRY_PROJECT_ENDPOINT` | Project endpoint from 8.5 |
| `JUDGE_DEPLOYMENT` | Judge deployment name |
| `BASELINE_AGENT` | `<agent-name>:<baseline-version>` |
| `CANDIDATE_AGENT` | `<agent-name>:<candidate-version>` |
| `ROUTING_EVALUATOR` | Registered evaluator name |

### 8.7 Run the workflow

1. Go to **Actions > Foundry support evaluation > Run workflow**.
2. Select the default branch and dataset `v2`. Choose `v3` only after you've committed the reviewed nine-row file from step 7.
3. Select **Run workflow** and open the run. The steps should run in this order:
   - **Prepare the action input**: checks the dataset and builds the input JSON. Each evaluator receives the dataset fields. The custom evaluator also receives `JUDGE_DEPLOYMENT` as its required `model` parameter.
   - **Sign in to Azure with GitHub OIDC**: exchanges the GitHub token for an Azure token.
   - **Compare the saved agent versions**: uploads the dataset, runs both agents on every row, runs the four evaluators and generates a comparison.
4. When the run finishes, open the run's **Summary** page to see the comparison table. Use **View run results** to see individual rows in Foundry.

### 8.8 Read the results

| Metric | Scale | What it tells you |
|---|---|---|
| `builtin.tool_call_success` | % of rows | Whether the agent used the File Search tool successfully. |
| `builtin.groundedness` | 1-5 | Whether the answer is supported by the `context`. |
| `builtin.similarity` | 1-5 | How close the answer is to `ground_truth`. |
| Routing evaluator | Pass rate 0-1 | Whether weekend routing is correct. It is only meaningful for W1-W4. |

Typical result: the routing evaluator improves from about **0.5** to **1.0**, because the baseline fails the four weekend rows and the fix passes them. Groundedness and similarity also go up, and tool success stays at 100%. This shows that the fix didn't affect how the agent retrieves information. The **Too few samples** label appears because eight rows aren't enough for a statistically significant result. Treat the change as a sign of direction, then confirm it by opening the individual W1-W4 rows.

### 8.9 Troubleshooting

| Symptom | Likely fix |
|---|---|
| **Run workflow** button is missing | The workflow isn't on the default branch. |
| `AADSTS70021` / no matching federated identity | The subject must use **Environment** `bootcamp-evals` and the exact `<owner>/<repo>`. |
| 401/403 after sign-in | Check that **Foundry User** is assigned on the Foundry resource and that the role assignment has taken effect. |
| Unknown evaluator | Set `ROUTING_EVALUATOR` to the catalog name from the URL, not the display name. |
| `requires ... parameters that are not provided: model` | Set `JUDGE_DEPLOYMENT`. The workflow passes it to the custom evaluator. |
| `get_version` / missing evaluator parameters | Keep the [SDK constraints](../.github/workflows/foundry-evals-constraints.txt). The pinned action needs `azure-ai-projects` 2.1.0. |
| `v3` is missing | Commit `support-golden-v3.jsonl` to the branch. |

After you change the workflow or constraints, start a **new** run. **Re-run jobs** reuses the old commit.

A green workflow means the comparison ran. It doesn't mean the agent passed. To block a release, add a threshold check (for example, the routing pass rate must be 1.0) and make that check required in branch protection. See [Microsoft's GitHub Action guidance](https://learn.microsoft.com/azure/foundry/how-to/evaluation-github-action).

