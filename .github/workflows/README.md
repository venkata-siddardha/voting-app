# Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `terraform.yml` | changes under `terraform/` | fmt, validate, tflint, trivy on every PR; plan on PR and apply on merge, both only once AWS OIDC is configured |

## Enabling the AWS jobs

`plan` and `apply` are skipped until the repository variable `AWS_ROLE_ARN` is set.
Until then the pipeline still runs fmt, validate, tflint and trivy — which is most of
its value and needs no credentials at all.

To enable them:

1. Create an IAM OIDC provider for GitHub in the AWS account:
   `token.actions.githubusercontent.com`, audience `sts.amazonaws.com`.
2. Create a role whose trust policy allows that provider, with a condition pinning
   `token.actions.githubusercontent.com:sub` to this repository — for example
   `repo:venkata-siddardha/voting-app:ref:refs/heads/main`. Without that condition any
   repository on GitHub could assume the role.
3. Attach the permissions the Terraform needs.
4. Set the repo variable: `gh variable set AWS_ROLE_ARN --body arn:aws:iam::<acct>:role/<role>`

**No access keys.** OIDC issues a short-lived token per run.

## Gating stage and prod

The `apply` job declares `environment: dev`. Create GitHub Environments named `stage`
and `prod` with required reviewers, and the corresponding jobs cannot start until a human
approves. That approval lives in repository settings, not in this YAML — so it cannot be
bypassed by editing the workflow in the same pull request.
