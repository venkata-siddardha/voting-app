# Workflows

| File | Purpose |
|---|---|
| `terraform.yml` | The pipeline. Static checks, plan on PR, apply dev on merge, manual promote to stage/prod. |
| `terraform-stack.yml` | Reusable workflow that plans or applies **one** stack. Called six ways rather than duplicated six times. |

## What runs when

| Event | Jobs |
|---|---|
| **Pull request** | fmt · validate (10 dirs) · tflint · trivy, then `plan` for every environment the diff touches — each posting its own PR comment |
| **Merge to main** | the same checks, then `apply` dev: `00-network` then `10-platform`, in that order |
| **Manual dispatch** | `apply` to stage or prod, choosing the layer |

## Two design decisions worth knowing

**Stage and prod are never applied by a merge.** Applying production infrastructure because
someone merged a pull request is how outages happen. Promotion is a deliberate
`workflow_dispatch` where a human picks the environment, and the GitHub Environment's
required reviewers gate it a second time before the job starts.

**Layers apply sequentially, never in parallel.** `10-platform` reads `00-network`'s remote
state, so applying both at once is a race. The `needs:` between them is the ordering.

## Path filtering

A change under `terraform/modules/**` affects all three environments, so all three are
planned. A change under `terraform/live/dev/**` plans dev only. Without this, every PR
plans six stacks and the signal drowns.

## Enabling the AWS jobs

Everything except plan/apply runs with no credentials. Those two skip themselves until the
repository variable `AWS_ROLE_ARN` is set.

1. Create an IAM OIDC provider for `token.actions.githubusercontent.com`, audience
   `sts.amazonaws.com`.
2. Create a role trusting it, with a condition pinning
   `token.actions.githubusercontent.com:sub` to this repository, e.g.
   `repo:venkata-siddardha/voting-app:*`. **Without that condition any repository on GitHub
   could assume the role.**
3. Attach the permissions the Terraform needs.
4. `gh variable set AWS_ROLE_ARN --body arn:aws:iam::<acct>:role/<role>`

No access keys anywhere — OIDC mints a short-lived token per run.

## Approval gates

Create GitHub Environments named `dev`, `stage` and `prod` under repo settings. Add required
reviewers to `stage` and `prod`. Those jobs then wait for a human.

The gate lives in **repository settings, not in this YAML** — so it cannot be bypassed by
editing the workflow in the same pull request. That is the separation-of-duties property,
and it is the reason to use Environments rather than an `if:` condition.

## Known gaps

- `trivy` reports without blocking (`exit-code: 0`). Flip it to `1` once the current
  findings are triaged. A gate that always fails gets ignored.
- No drift detection. A nightly `plan` across all stacks that alerts on any diff would
  catch changes made outside the pipeline.
- No cost estimation. Infracost on the plan would surface "this PR adds $340/month".
