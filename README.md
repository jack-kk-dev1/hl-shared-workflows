# hl-shared-workflows

Central workflows for the Harborline Logistics GH-500 labs.

| Workflow | Purpose |
|---|---|
| `.github/workflows/dependency-review.yml` | Blocks pull requests that add dependencies with known high-severity vulnerabilities. Used as a required workflow in an organization ruleset. |

**Where this repository must live:** a ruleset can only require workflows from a repository in the **same organization** as the ruleset. Create your copy of this template in your lab organization (`hl-warehouse-<your-github-username>`), keep the name `hl-shared-workflows`, and keep it out of the ruleset's target repositories. In the repository's **Settings > Actions > General > Access**, allow access from repositories in the organization, so the ruleset can use the workflow.

Do not edit the workflow until a lab tells you to.
