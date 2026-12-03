# OIDC setup for the ECR workflow

**Learning request:** Teach the OIDC flow shown in the supplied picture and connect it to this project's ECR workflow. (The name is **OIDC**, for OpenID Connect.)

## The direct answer

The picture's five numbered steps are **one-time AWS setup**. They tell AWS which GitHub workflow may borrow an IAM role and what that role may do. After setup, each run of [`ecr_oidc.yml`](../.github/workflows/ecr_oidc.yml) gets a short-lived identity token from GitHub, presents it to AWS, receives temporary AWS credentials, and uses them to push a Docker image to ECR. You do not run the five setup commands for every commit.

Think of the OIDC token as a signed statement from GitHub: *this workflow run belongs to this repository and branch*. AWS checks that statement against the role's **trust policy** before issuing credentials. The role's **permissions policy** then limits what those credentials can do. These are two different checks: **who may use the role** and **what the role may do**.

```mermaid
flowchart LR
    G[GitHub workflow] -- identity token --> A[AWS checks role trust]
    A -- temporary credentials --> R[Workflow uses IAM role]
    R -- allowed ECR actions --> E[ECR image push]
```

This is the run-time flow. The picture's setup steps create the AWS objects that make the two middle arrows possible.

## Follow the picture: one-time AWS setup

### 1. Set environment variables

The picture begins with `export AWS_REGION=...`, `GITHUB_USER=...`, `GITHUB_REPO=...`, and `ROLE_NAME=...`. These are shortcuts for the **setup commands you run in your terminal**. `AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)` reads the account of the AWS credentials already configured in that terminal. It does not authenticate GitHub Actions.

Use your real GitHub owner, repository, and AWS account. The names in the picture and README are examples. The values must agree with the trust policy and workflow that follow.

### 2. Create the GitHub OIDC provider in AWS IAM

`aws iam create-open-id-connect-provider` registers GitHub as an identity provider in your AWS account. The **provider URL** identifies who issued the token: `https://token.actions.githubusercontent.com`. The **audience** `sts.amazonaws.com` means the token is intended for AWS Security Token Service (STS), the AWS service that issues temporary credentials.

Use that exact provider URL. The provider URL in the supplied picture appears to contain a typo; the [project README](../README.md) and [AWS documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc_secure-by-default.html) use `token.actions.githubusercontent.com`. The picture also supplies a fixed certificate thumbprint. Current [AWS guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc_verify-thumbprint.html) says a thumbprint is optional when creating the provider with the CLI because IAM can retrieve it, so verify any value before reusing a copied command.

### 3. Create the role's trust policy

The picture writes `trust-policy.json`. The policy names the GitHub provider as the federated principal and permits the action `sts:AssumeRoleWithWebIdentity` **only when token claims match**. The key lines in the [README's example](../README.md) are:

```json
"Action": "sts:AssumeRoleWithWebIdentity",
"Condition": {
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:${GITHUB_USER}/${GITHUB_REPO}:ref:refs/heads/main"
  }
}
```

The `aud` claim checks the intended audience. The `sub` claim checks the exact GitHub owner, repository, and `main` branch. For example, under GitHub's name-only subject format, a repo called `myteam/sample-app` would produce `repo:myteam/sample-app:ref:refs/heads/main`. A workflow from another repo or branch would fail this check. The `${...}` placeholders shown here are expanded by the shell when the README creates the JSON file; they are not literal values AWS should receive.

**Current GitHub variation:** The example above uses GitHub's name-only `sub` format. [GitHub's AWS OIDC guide](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) says repositories created after July 15, 2026, or opted in to immutable subject claims, include numeric owner and repository IDs in `sub`, such as `repo:myteam@123/sample-app@456:ref:refs/heads/main`. An AWS trust policy using the name-only value will reject a token with the ID-bearing value. Check the actual token's `sub` before choosing the trust-policy value. A manually dispatched run from another branch also has a different `sub`.

### 4. Create the IAM role

`aws iam create-role --role-name $ROLE_NAME --assume-role-policy-document file://trust-policy.json` creates the role and attaches the trust policy from step 3. At this point, a matching GitHub workflow may **assume** the role, meaning AWS can lend it temporary credentials. Trust by itself does not grant permission to push to ECR.

### 5. Attach ECR permissions

The picture attaches `AmazonEC2ContainerRegistryPowerUser` to the role. This is a **permissions policy**: it permits ECR operations after GitHub has successfully assumed the role. The README uses the same policy. The role must have suitable ECR permissions for the target repository; the picture's managed policy is broad for a small push-only pipeline.

The [README](../README.md) also shows optional verification commands between and after these steps. They inspect the policy or role; they are not part of the OIDC token exchange.

## What happens on each push to `main`

After the AWS setup, the project's OIDC workflow runs when its `on: push` condition matches `main`. These are the important lines from [`ecr_oidc.yml`](../.github/workflows/ecr_oidc.yml):

```yaml
permissions:
  id-token: write
  contents: read

- name: Configure AWS Credentials Using OIDC
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::265xxxxxx:role/github-actions-ecr-role
    aws-region: ap-southeast-1
```

`id-token: write` lets the job request an OIDC token from GitHub; it does **not** by itself grant AWS write access. `configure-aws-credentials` requests that token and asks AWS STS to assume the named role. AWS checks the provider, `aud`, and `sub` against the role's trust policy. If they match, STS returns temporary AWS credentials for the role. [GitHub's OIDC guide](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) describes this exchange.

The later workflow steps use those credentials to log Docker in to ECR, set up Buildx, and build and push the image. The Docker command is the same basic build-and-push flow covered in [lesson 001](001-ecr-workflow.md). OIDC changes **how the job gets AWS credentials**; it does not change what a Docker image is or deploy the image to ECS. The workflow still needs a real account ID in both its role ARN and image destination; its checked-in values are placeholders.

## Two boundaries to remember

**GitHub identity → AWS credentials:** The token proves the run's identity. The trust policy decides whether AWS will issue temporary role credentials. A `sub` mismatch, such as a wrong repository or branch, stops the flow here.

**AWS credentials → ECR operation:** The role's permissions decide whether the authenticated run can push. Passing the trust check does not guarantee ECR access. This distinction helps you locate an error: an STS assume-role failure points to identity or trust; an ECR access-denied failure points to permissions or repository configuration.

As with lesson 001, this workflow file is nested under the top-level repository. GitHub would discover it only if `ecr-pipeline` were its own repository root, or if the workflow were placed at the top-level `.github/workflows/` and its paths adjusted.

## Check your understanding

1. Which picture step decides **which repo and branch** may assume the role? Which step decides **what the role may do in ECR**?
2. Trace a push from `main`: who issues the OIDC token, who checks it, and who issues temporary AWS credentials?
3. If a workflow from `dev` tries to use this role, where would you expect it to fail, given the shown `sub` condition?

Try answering in your own words. The key mental model is: **set up trust and permissions once; exchange a fresh token for temporary credentials on each run**.
