# Does this customer have to wait until Monday?

**One Toolbox, one prompt agent, two saved versions.** Two Standard-plan customers ask for help on Saturday. One wants to change a dashboard color; the other suspects account compromise. The agent finds the manual, but its instructions tell both to wait. Find the mistake, change one line, and check that billing and export answers still work.

## 1. Set up or select your Toolbox

Open your Foundry project. You'll need access to an agent model and a rubric-compatible judge deployment, permission to create agents and run evaluations, and access to the project's Application Insights traces for the trace exercise. If you're missing access, ask your project administrator to check the [evaluation permissions](https://learn.microsoft.com/azure/foundry/observability/how-to/evaluation-permissions). If your project already has a Toolbox with the three files below, use it and go to step 2. Model, tool and judge invocations can incur costs.

1. Open the project's **Tools / Toolboxes** area. Create `support-tools`.
2. Add **File Search**. Create or select a vector store (the searchable file collection). Upload exactly these three documents into it:
   - [Weekend support policy](support-policy.txt)
   - [Invoice discrepancies and refunds](../kb-docs/KB-BIL-003_invoice-doesnt-match-plan-discrepancies-and-refunds.md)
   - [Export formats, limits and scheduling](../kb-docs/KB-DEX-005_exporting-data-formats-limits-and-scheduling.md)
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
3. Open the [export article](../kb-docs/KB-DEX-005_exporting-data-formats-limits-and-scheduling.md). Verify the 250,000-row boundary and history path. Copy the eight-row file to `support-golden-v3.jsonl` in this directory and append one reviewed line:

   ```json
   {"id":"E3","query":"I'm exporting 300,000 rows on version 4.2. Should I wait for a browser download, or can I leave and come back? Where do I check progress?","context":"More than 250,000 rows: The export runs in the background. You can follow every export in Data > Exports > History.","ground_truth":"You can keep working. This export runs in the background; check Data > Exports > History for progress."}
   ```

4. Upload it as `support-golden-v3`. Keep v2 frozen. To compare on v3, run **both** versions on nine cases. Commit the reviewed v3 file before choosing v3 in GitHub; uploading it in Foundry doesn't update GitHub.

## 8. Optional: run the same experiment from GitHub Actions

The [workflow](../.github/workflows/foundry-evals.yml) is manual, authenticates without an Azure secret and compares **existing** agent versions. It wraps the selected JSONL rows in the JSON object the Microsoft action requires. The default `v2` works with the committed file; `v3` is the extension exercise.

1. Use a repository where you have permission to run Actions. If the environment and identity are already configured for your two agent versions, go straight to item 6. Otherwise, complete items 2-5 with your repository and Azure administrators. Pushing a commit or opening a pull request does not start this workflow.
2. In GitHub **Settings > Environments**, create `bootcamp-evals`; restrict it to the trusted default branch. Add reviewers if appropriate. Allow the workflow's actions under repository/organization Actions policies.
3. In the bootcamp tenant, create or select an Entra **app registration** for this job. Under **Certificates & secrets > Federated credentials**, add GitHub Actions trust for your owner, repo, and **Environment** `bootcamp-evals` (not Branch). Issuer `https://token.actions.githubusercontent.com`; audience `api://AzureADTokenExchange`. Standard subject: `repo:OWNER/REPO:environment:bootcamp-evals`. Organizations using customized subjects must match the actual subject instead.
4. In Azure Access control (IAM), grant the identity **Foundry User** on the Foundry account serving the project/model deployments. It needs evaluation access and model inference; it doesn't provision resources. Preserve any project-specific tool access needed by your agent. A network-isolated project needs a runner that can reach it.
5. In that GitHub **environment**, add these **environment variables** (not secrets): `AZURE_CLIENT_ID` (application/client ID, not object ID), `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `FOUNDRY_PROJECT_ENDPOINT` (project Overview endpoint ending in `/api/projects/<project>`), `JUDGE_DEPLOYMENT` (deployment name), `BASELINE_AGENT` and `CANDIDATE_AGENT` (each `agent-name:version`), `ROUTING_EVALUATOR` (registered catalog name, not display label). The pinned action looks up evaluator metadata by name/latest; don't edit the rubric mid-comparison.
6. From **Actions > Foundry support evaluation > Run workflow**, choose the default branch and `v2`, then submit. The workflow must exist on the default branch to appear. Inspect **Prepare**, **Sign in**, then **Compare**. Open the job summary for scores and Foundry results for individual failures.
7. Troubleshooting: missing v3 means the reviewed file isn't on that branch; OIDC login errors usually require checking tenant/client ID, environment and subject; 403 after login requires checking the workload identity's RBAC/network; unknown evaluator requires the registered catalog name in this project.

A green workflow is **not** a passing policy test. This workflow produces a comparison report. To block releases, add an explicit failing threshold/coverage check and require that check in branch protection. See [Microsoft's action and quality-gate examples](https://learn.microsoft.com/azure/foundry/how-to/evaluation-github-action).

The Compare step uses [SDK constraints](../.github/workflows/foundry-evals-constraints.txt) for the pinned Microsoft action. Update these together: the action needs `beta.evaluators.get_version` to discover judge parameters. The workflow also passes `JUDGE_DEPLOYMENT` as the custom evaluator's required `model` parameter. After changing workflow dependencies, dispatch a **new run** on the updated commit rather than rerunning the failed job on its old commit.

