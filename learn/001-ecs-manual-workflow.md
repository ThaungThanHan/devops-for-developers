# How the manual ECS workflow runs

**Learning request:** Review and teach `.github/workflows/week4-ecs-prod-manual.yml`, especially its manual trigger.

**Direct answer:** The workflow has two triggers. A push to `dev` runs it automatically only when a matching path changes. `workflow_dispatch` lets someone start it from GitHub Actions. The `Set Target Stage` step labels *every* manual run `prod`, even if the person selects a branch other than `main`. Today the workflow attempts to build and push a Docker image to ECR; its ECS deployment step only prints messages. The current build path is likely to fail, as explained below.

## The mental model

A **trigger** starts a workflow. A **job** runs on a GitHub runner. **Steps** inside the job execute in order. Here, the event decides the image's stage label; it does not select an ECS cluster or perform a deployment.

```mermaid
flowchart LR
    A[Push to dev with matching path] --> C[Run docker-ci job]
    B[Manual Run workflow] --> C
    C --> D[Choose stage and image tag]
    D --> E[Assume AWS role and log in to ECR]
    E --> F[Attempt build and push]
    F --> G[Print dummy ECS stage]
```

In this diagram, the two left boxes are alternative starts. Both lead to the same job. The final box does not change an ECS service.

## What starts it?

The actual trigger block is:

```yaml
on:
  push:
    branches:
      - dev
    paths:
      - week-4/day-2/ecs-github-actions/**
      - .github/workflows/week4-ecs-prod-manual.yml
  workflow_dispatch:
```

For an automatic run, **both** conditions must hold: the push is to `dev`, and the push changes at least one of the listed paths. A push to `main` does not meet the branch condition. A `dev` push changing only an unrelated directory does not meet the path condition. These filters belong to `push`; they do not restrict manual runs.

`workflow_dispatch` is aligned with `push`, so it is a second trigger. In GitHub Actions, the **Run workflow** menu lets the person choose a branch. The workflow must exist on the repository's default branch for the manual trigger to be available. Merely naming a file “manual” has no effect.

**Source:** [trigger block](../.github/workflows/week4-ecs-prod-manual.yml#L1-L10). **GitHub behavior:** [manual runs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow) and [branch plus path filters](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow).

## What does “prod” mean in this file?

This step examines the event name:

```yaml
- name: Set Target Stage
  id: stage
  run: |
    if [ "${{ github.event_name }}" = "workflow_dispatch" ]; then
      echo "target_stage=prod" >> $GITHUB_OUTPUT
    else
      echo "target_stage=${{ github.ref_name }}" >> $GITHUB_OUTPUT
    fi
```

`github.event_name` is `workflow_dispatch` for a manual run and `push` for an automatic push run. `$GITHUB_OUTPUT` makes `target_stage` available to later steps as `steps.stage.outputs.target_stage`. On a `dev` push, `github.ref_name` is `dev`; on **any** manual run, the first branch assigns `prod`. The selected manual branch still supplies its own commit and files. This code does not require that branch to be `main`.

The next step takes the first seven characters of `github.sha` and builds an ECR image URI. For example, if the commit begins `abcdef1`, a `dev` push yields a tag like `dev-abcdef1`; a manual run of that same commit yields `prod-abcdef1`. The stage is a **tag prefix** at this point, not a protected deployment environment.

**Source:** [stage selection](../.github/workflows/week4-ecs-prod-manual.yml#L32-L39), [image URI](../.github/workflows/week4-ecs-prod-manual.yml#L41-L48), and [SHA setting](../.github/workflows/week4-ecs-prod-manual.yml#L16-L21).

## What happens after the trigger?

1. `actions/checkout@v4` checks out the commit being run.
2. The two shell steps calculate `target_stage` and the full ECR image URI.
3. `aws-actions/configure-aws-credentials@v4` requests an OIDC token and assumes the named IAM role. The top-level `permissions` gives the job `id-token: write` for that request and `contents: read` for repository access. The IAM role's trust policy and permissions must also permit the operation.
4. `aws-actions/amazon-ecr-login@v2` authenticates Docker to ECR.
5. `docker/setup-buildx-action@v3` sets up Buildx. The shell command attempts a `linux/amd64` build and uses `--push` to publish the image URI produced earlier. The build path problem below likely stops this step.
6. `Dummy ECS Deploy Stage` prints the stage and URI. Its `aws ecs ...` lines are inside `echo` commands, so they are displayed, not executed.

**Source:** [job steps](../.github/workflows/week4-ecs-prod-manual.yml#L23-L78).

## Review findings that affect a real run

**The Docker build path looks wrong for this repository.** The workflow runs `docker buildx build -f Dockerfile .` without a `working-directory`. After checkout, that points at the repository root, where there is no `Dockerfile`. The relevant Dockerfile is under `week-4/day-2/ecs-github-actions/`. A future edit could set that directory as the build context and adjust `-f` accordingly. This is a source review finding; no GitHub run was executed for this lesson.

**Manual does not mean main-only.** The person can choose another branch, but the code still gives its image a `prod-` tag. If production images must come only from `main`, the workflow needs an explicit branch condition or a separate protected deployment job.

**The name promises more than the code does.** The workflow title says “ECS Pipeline,” but there is no active `register-task-definition` or `update-service` command. An ECR image push is the current final AWS change.

**Local state:** At review time this workflow file was untracked in Git. It must be committed and present on the remote default branch before GitHub can offer its manual run button. The lesson describes the local file, not a verified remote workflow run.

## Try tracing it yourself

Without changing the file, predict what happens for each case. Say whether a run starts automatically, what `target_stage` becomes if it runs, and whether ECS is updated:

1. Push to `dev` changing only `README.md` at the repository root.
2. Push to `dev` changing `week-4/day-2/ecs-github-actions/app.py`.
3. Manually select `main` in **Run workflow**.
4. Manually select `dev` in **Run workflow**.

Then find the exact line you would change to make manual runs use the selected branch as the stage. Share your answers before checking a solution.
