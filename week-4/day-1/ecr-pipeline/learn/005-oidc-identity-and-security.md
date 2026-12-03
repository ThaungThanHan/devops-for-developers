# OIDC: how this GitHub workflow gets AWS access

**Your questions:** Where does OIDC come from? How do GitHub and AWS use it? Why use it instead of saved AWS keys? What happens when keys change, and what can go wrong?

**Short answer:** GitHub gives each permitted workflow run a signed identity token. The AWS credential action sends it to AWS. AWS checks the token against the role's trust policy, then gives the run temporary AWS credentials. Your workflow uses those credentials to push to ECR. No IAM user's permanent access key needs to be stored in GitHub.

Think of the token as a short-lived note saying **“this run came from this GitHub repository and branch.”** The AWS role is a separate thing: it decides both who may borrow it and what they may do after borrowing it.

## Where does OIDC come from? Who provides it?

**OIDC** means *OpenID Connect*. It is a standard way to pass a signed statement of identity. In this case, **GitHub provides the token** from `token.actions.githubusercontent.com`. AWS does not create the GitHub token. AWS reads and checks it.

There are two credentials in this story:

1. **GitHub OIDC token:** proves facts about one workflow run, such as its repository and branch.
2. **Temporary AWS credentials:** issued by AWS after it accepts that token. These let the run call ECR within the role's permissions.

The OIDC token is **not** an AWS access key. [GitHub's OIDC reference](https://docs.github.com/en/actions/reference/security/oidc) describes how a permitted job requests the token; [AWS STS](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html) describes the temporary credentials it returns.

## How does GitHub know to use it?

GitHub reads [the active workflow](../../../../.github/workflows/ecr-pipeline-oidc.yml) after a matching push to `main` or a manual start. These real lines matter:

```yaml
permissions:
  id-token: write
  contents: read

- name: Configure AWS Credentials Using OIDC
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::541259832476:role/github-actions-ecr-role
    aws-region: ${{ env.AWS_REGION }}
```

`id-token: write` allows the job to **request** a GitHub identity token. Despite the word `write`, it does not grant AWS write access. `configure-aws-credentials` requests the token and sends it to AWS to ask for the named role. It then makes the temporary AWS credentials available to later steps, including ECR login. GitHub does not choose an AWS role on its own; the `role-to-assume` line chooses it. [GitHub's AWS guide](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) and the [credential action's guide](https://github.com/aws-actions/configure-aws-credentials) describe this flow.

```text
GitHub runs workflow → GitHub issues token → AWS checks token
→ AWS lends role credentials → workflow logs in to ECR and pushes
```

## How does AWS know this run is trusted?

AWS has a GitHub OIDC provider registered in IAM. The role's [trust-policy.json](../trust-policy.json) names that provider and checks two important parts of the token:

```json
"token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
"token.actions.githubusercontent.com:sub": "repo:ThaungThanHan@49096143/devops-for-developers@1457264632:ref:refs/heads/main"
```

`aud` says the token is meant for AWS STS, the AWS service that lends temporary credentials. `sub` says which GitHub repository and branch the run comes from. AWS also validates that the token came from the registered provider and is valid. If the checks pass, AWS lets the run assume the role. The role's **permissions policy** then determines whether it may perform ECR operations. These are two separate checks: **may this run use the role?** and **may this role push to ECR?** [AWS's GitHub OIDC guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html) recommends limiting trust to the intended repository or branch.

In [our failed run](004-ecr-pipeline-failure-case-study.md), AWS rejected an earlier trust policy because its `sub` did not match the token's ID-bearing repository name. After that was fixed, the next run passed role assumption but ECR login was blocked by a separate Region policy. This shows that a successful OIDC check does not guarantee every AWS action will succeed.

## Why is this safer than AWS keys in GitHub Secrets?

With the older approach, you create an **IAM user access key ID and secret access key** and save them in GitHub Secrets. Those keys remain usable until you deactivate or delete them. If someone copies them, they may be able to use them outside the workflow for as long as they remain active.

With this OIDC setup, GitHub stores no permanent AWS key for the job. The run receives temporary AWS credentials only after AWS checks its identity. AWS credentials from this kind of role assumption expire; the default STS session is one hour, though it can be configured differently. This reduces how long a stolen credential can be used, but it does **not** make the workflow impossible to attack. [AWS STS session duration](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html).

## What if an access key ID or secret access key changes?

If you mean the **IAM user's keys** used by your local AWS CLI, changing or deleting them affects that local CLI and any other system using them. You must update those systems' saved keys. It does **not** require changing this GitHub workflow: this workflow uses OIDC and the role, not that IAM user's keys. [AWS explains key rotation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id-credentials-access-keys-update.html).

The temporary AWS credentials used by an OIDC run are different. AWS issues a fresh set when a new run assumes the role; you do not copy their access key ID and secret key into GitHub Secrets. If you change the role's trust policy or permissions, future attempts to assume or use the role can change. The local `trust-policy.json` only affects AWS after you apply it with `aws iam update-assume-role-policy`.

## What could still be exploited?

- **Someone can change trusted code on `main`.** The trust policy checks the repository and branch, not whether a particular change is safe. A malicious workflow change on `main` could request the same role. Protect `main` with review and limit who can edit workflows.
- **The role trusts too much.** A broad `sub` condition could let another branch or repository use it. Keep the exact repository and branch condition shown above.
- **The role has too many permissions.** If its ECR policy permits more than the job needs, a compromised run can do more damage. Give the role only the AWS actions and repositories it needs.
- **A workflow step or third-party action is compromised.** Code running in the job after AWS credentials are issued could misuse or copy them. Review actions and avoid running untrusted code in a job that has AWS access. [GitHub's workflow security guidance](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) explains the risk of running untrusted code with privileged access.

For this project, the workflow runs on `main` changes to the pipeline path or by manual start. The path filter decides **when to start a run**; the AWS `sub` condition decides **which repository and branch may assume the role**. Neither one checks the contents of the Dockerfile for safety.

**Try explaining it:** If your local IAM user's access key is deleted tonight, why can tomorrow's GitHub workflow still push to ECR? Then point to the two lines in the workflow that make GitHub request an OIDC token and choose the AWS role.

Related reading: [OIDC setup lesson](002-oidc-for-ecr.md) and [failure case study](004-ecr-pipeline-failure-case-study.md).
