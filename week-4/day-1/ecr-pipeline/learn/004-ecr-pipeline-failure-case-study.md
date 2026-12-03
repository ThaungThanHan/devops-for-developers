# Case study: two gates before the ECR image push

The `ecr-pipeline` workflow now builds a Docker image and pushes it to Amazon ECR. It failed twice before reaching the build. Each failure was at a different gate: first AWS did not trust GitHub's OIDC identity, then an AWS project policy blocked ECR access in the configured Region.

**Outcome:** [GitHub Actions run 4](https://github.com/ThaungThanHan/devops-for-developers/actions/runs/47071636456) completed successfully. Its log shows an image pushed as `541259832476.dkr.ecr.ap-southeast-2.amazonaws.com/learndevopsnow:e739b54`. This workflow publishes an image; it does not deploy it to a running service.

## The path through the workflow

[The active workflow](../../../../.github/workflows/ecr-pipeline-oidc.yml) runs from the repository's top-level `.github/workflows/` directory. A push to `main` that changes this pipeline folder or the workflow file triggers it. The relevant path is:

```text
GitHub Actions run
  → GitHub OIDC token → AWS IAM role assumption
  → ECR login → Docker build → ECR image push
```

An **OIDC token** is a signed identity statement about the GitHub run. AWS checks the role's **trust policy** before issuing temporary role credentials. An **SCP** (service control policy) is a separate AWS Organizations guardrail that can deny an action even after the role is assumed. The two checks happen at different points.

## Failure 1: AWS rejected the OIDC role assumption

[Run 2](https://github.com/ThaungThanHan/devops-for-developers/actions/runs/47067517939) stopped at **Configure AWS Credentials Using OIDC**. Its log ended with:

```text
Could not assume role with OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity
```

The role's trust policy expected a GitHub `sub` (subject) claim in this form:

```text
repo:ThaungThanHan/devops-for-developers:ref:refs/heads/main
```

The diagnostic step printed the actual claims from that run:

```text
sub: repo:ThaungThanHan@49096143/devops-for-developers@1457264632:ref:refs/heads/main
aud: sts.amazonaws.com
```

The `aud` (audience) matched the trust policy. The `sub` did not: this repository's token includes numeric owner and repository IDs. The trust policy used `StringEquals`, so even that difference caused AWS to reject the role assumption. The role ARN and account number were not the mismatch shown by this evidence. [GitHub documents the numeric ID subject form for newer repositories](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws).

The fix was to change the `sub` condition in [trust-policy.json](../trust-policy.json) to the exact value observed in the token, then update the **existing role's trust policy** in AWS. Editing the local JSON file alone could not change the live role. After the update, the next run authenticated as `github-actions-ecr-role`, which confirms it passed this gate. The temporary claim-printing step was then removed from the active workflow.

## Failure 2: the role worked, but ECR login was denied

[Run 3](https://github.com/ThaungThanHan/devops-for-developers/actions/runs/47069717832) passed **Configure AWS Credentials Using OIDC** and failed at **Login To Amazon ECR**. Its log showed:

```text
Authenticated as assumedRoleId ...:GitHubActions
User: arn:aws:sts::541259832476:assumed-role/github-actions-ecr-role/GitHubActions
is not authorized to perform: ecr:GetAuthorizationToken
with an explicit deny in a service control policy
```

That `assumed-role` identity matters: GitHub had already obtained temporary AWS credentials. Giving the local IAM user `ericlimmm115` more ECR permissions would not fix this run. Nor would adding an allow to the role override an **explicit deny** in an SCP.

The workflow was set to `ap-southeast-1`, while the user's AWS project was configured for `ap-southeast-2`. AWS documents [Region restrictions for projects](https://docs.aws.amazon.com/accounts/latest/reference/scps-and-rcps-for-projects.html). The observed denial plus the Region mismatch supported changing the workflow's `AWS_REGION` to `ap-southeast-2`. The workflow passes that value to `configure-aws-credentials`; the ECR login and image address then use the same Region. The next run passed ECR login, supporting the Region mismatch as the cause of this denial. The exact internal condition of the managed SCP was not inspected.

The [active workflow](../../../../.github/workflows/ecr-pipeline-oidc.yml) now contains:

```yaml
env:
  AWS_REGION: ap-southeast-2

# In the configure-aws-credentials step:
with:
  aws-region: ${{ env.AWS_REGION }}
```

The trust policy did **not** need a Region change. It checks the GitHub token's issuer, audience, and subject; the ECR Region is selected by the workflow.

## Successful run and what it proves

[Run 4](https://github.com/ThaungThanHan/devops-for-developers/actions/runs/47071636456) passed role assumption, ECR login, Docker build, and image push. Its log shows a login to `541259832476.dkr.ecr.ap-southeast-2.amazonaws.com` and a completed manifest push for `learndevopsnow:e739b54`. The tag is the first seven characters of the commit SHA, as specified in the workflow.

The build command also points to [this folder's Dockerfile](../Dockerfile) and uses this folder as the build context. That path had been corrected before Docker ran; it was a preventive fix, **not** an observed cause of either failed run.

## Debugging pattern to reuse

1. Find the first failed step. A later skipped step cannot be the cause of an earlier failure.
2. At **Configure AWS Credentials**, compare the live role's trust conditions with the token's actual `sub` and `aud`. Check the account and role ARN too.
3. At **ECR login**, confirm which AWS identity was assumed, then read the denied action and any explicit deny source. Check the workflow Region against the project's Region.
4. At **Docker build or push**, inspect the Dockerfile path, build context, image URI, repository, tag, and actual push log.

**Check your understanding:** If a future run passes OIDC configuration but fails at ECR login, what does that tell you about the trust policy? If ECR login passes but Docker cannot find `app.py`, which two paths in the build command would you inspect?

Related lessons: [ECR workflow](001-ecr-workflow.md) and [OIDC for ECR](002-oidc-for-ecr.md).
