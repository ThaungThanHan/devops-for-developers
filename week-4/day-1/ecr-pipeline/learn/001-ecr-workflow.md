# How `ecr.yaml` builds and pushes an image to ECR

**Learning request:** Understand the steps in `ecr.yaml` so you can recognize what an ECR CI/CD workflow looks like.

## The direct answer

When a commit is pushed to `main`, this workflow checks out the code, authenticates to AWS with stored access keys, logs Docker in to Amazon ECR, prepares Docker Buildx, then builds and pushes a Docker image. The **Dockerfile is a recipe**; the **image is the built artifact** that ECR stores. This workflow ends after the push. It contains no deployment step.

Imagine changing the Flask app's response and pushing that commit. The workflow's intended output is an ECR image tagged with the first seven characters of that commit's SHA, such as `abc1234`. A separate deployment process would need to tell a runtime such as ECS to use that image.

```mermaid
flowchart LR
    A[Push commit to main] --> B[GitHub Actions runner]
    B --> C[Build image from Dockerfile]
    C --> D[Push tagged image to ECR]
    D -. Separate workflow or step needed .-> E[Deploy image]
```

The solid arrows are implemented in [`ecr.yaml`](../.github/workflows/ecr.yaml). The dashed arrow is a possible next stage, not behavior in this file.

## Before the workflow runs

The AWS account and region must be correct, the ECR repository named `learndevopsnow` must be available, and the GitHub repository must have `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` secrets for credentials allowed to push to ECR. The account ID in this example is a placeholder. Those are configuration requirements, not steps performed by the workflow.

GitHub only discovers workflow files under `.github/workflows/` **at the Git repository root**. In this checkout, `ecr.yaml` is nested under `week-4/day-1/ecr-pipeline/`, so GitHub will not run it as a workflow for the top-level repository. It would be discoverable if this project directory were its own repository root, or if the workflow were moved to the top-level `.github/workflows/` and its Docker build paths were adjusted.

## Read the workflow in execution order

### 1. Trigger and shared values

```yaml
on:
  push:
    branches:
      - main

env:
  AWS_REGION: ap-southeast-1
  ECR_REPOSITORY: learndevopsnow
  AWS_ACCOUNT_ID: 265xxxxxx # Replace Your ASW ACCOUNT ID
  IMAGE_TAG: ${{ github.sha }}
```

`on` says *when*: a push to `main`. `env` gives later shell commands their inputs. `github.sha` is the commit identifier, which makes the image tag traceable to source. The values in `env` do not authenticate to AWS; the credential step does that.

### 2. Start a job and fetch source

```yaml
jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4
```

GitHub starts an Ubuntu runner for the job. `actions/checkout` places repository files on that runner so Docker can read the build context. Later steps run on the same runner in the order shown. If a step fails, later steps normally do not run.

### 3. Authenticate AWS, then log Docker in to ECR

```yaml
- name: Configure AWS Credentials Using Access Key
  uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: ap-southeast-1

- name: Login To Amazon ECR
  uses: aws-actions/amazon-ecr-login@v2
```

The first action gives AWS credentials to later steps. `${{ secrets... }}` means GitHub supplies stored secret values; they are not written directly into the YAML. The next action uses those AWS credentials to log **Docker** in to ECR. Both are needed: AWS authentication lets the runner request access, while Docker's registry login lets `docker buildx` push an image.

This file uses **access keys**, not OIDC. The sibling [`ecr_oidc.yml`](../.github/workflows/ecr_oidc.yml) replaces the access-key step with an assumed IAM role and adds `id-token: write`. Its build and push idea is otherwise similar. The nearby [`README.md`](../README.md) mainly documents that OIDC setup, so do not assume it describes the credentials used by `ecr.yaml`.

### 4. Prepare Docker's builder

```yaml
- name: Set Up Docker Buildx
  uses: docker/setup-buildx-action@v3
```

Buildx provides the builder used by the next `docker buildx build` command. This step prepares the tool; it does not build or upload an image by itself.

### 5. Build, tag, and push the image

```yaml
docker buildx build \
  --platform linux/amd64 \
  --push \
  -f Dockerfile \
  -t $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:${IMAGE_TAG::7} \
  .
```

Read the last line's `.` as **the current directory**, which Docker uses as its build context. `-f Dockerfile` selects the recipe in that context. This project's [`Dockerfile`](../Dockerfile) starts from Python, installs `requirements.txt`, copies `app.py`, and sets the command that runs the Flask app when a container starts. The workflow builds the image; it does not start the Flask app on the runner.

`--platform linux/amd64` selects the output architecture. `-t` assigns a full ECR image name: account registry, region, repository, and tag. In Bash, `${IMAGE_TAG::7}` takes the first seven characters of the commit SHA. `--push` uploads the built image to ECR as part of this build command; there is no separate `docker push` step.

For example, with account `123456789012` and SHA `abc1234...`, the tag would have this shape:

```text
123456789012.dkr.ecr.ap-southeast-1.amazonaws.com/learndevopsnow:abc1234
```

That is an **illustrative** address, not a verified image in this AWS account.

## What part is CI, and what part is CD?

The trigger, checkout, build, and push form an automated **CI build and publish pipeline**. ECR is the image registry: it stores the result for another system to pull. This file does not run tests, register a new ECS task definition, update an ECS service, or verify a deployment. Calling it a full deployment pipeline would imply work the source does not show.

To trace a failure, find the first failed step in the GitHub Actions run. A failure at AWS credential configuration points toward the secrets or AWS authorization. A failure at ECR login concerns registry access. A failure at build and push could involve the Dockerfile, build context, image tag, repository, or push permission. These are investigation starting points, not a diagnosis of a run we observed.

## Check your understanding

1. Why does `docker buildx build` need both `-f Dockerfile` and the final `.`?
2. If a push to `main` has SHA `d4e5f678...`, what tag will this workflow use, and which step uploads it?
3. After the ECR push succeeds, what additional action would be needed for an ECS service to run the new image?

Try answering from the YAML before looking back at the explanation. Being able to trace those three points is the useful first checkpoint for reading an ECR workflow.
