# Assess: ECR pipeline flow

**Topic:** The monorepo workflow for `week-4/day-1/ecr-pipeline`, OIDC authentication, Docker build, and ECR publishing.

**How to use this assessment:** Answer one question at a time in your own words. You may inspect the repository files and use normal developer tools. I will compare each answer with the current source, give feedback, and then ask the next question. This record contains no answer key.

**Source for this activity:** [Top-level workflow](../../../../.github/workflows/ecr-pipeline-oidc.yml), [Dockerfile](../Dockerfile), and [OIDC lesson](002-oidc-for-ecr.md). The assessment uses the files as they exist when each answer is reviewed.

## Question 1 — Trace the first build

Suppose you push a change to `week-4/day-1/ecr-pipeline/app.py` on `main`. Which workflow file will GitHub run for this monorepo? In its current `docker buildx build` command, where will Docker look for the Dockerfile and build context? Assuming AWS authentication and ECR permissions succeed, do those paths let Docker build this app? Explain your reasoning from the workflow.

**Your answer:** “the workflow file in root directory's .github/workflows/ecr-pipeline-oidc.yml runs. docker files are in week-4/day-1/ecr-pipeline and they can run because the workflow file is specifically for that path.”

**Feedback:** You correctly identified the workflow file and the app folder. The `on.push.paths` entry makes the change *trigger* this workflow; it does not set Docker's file locations. In the `docker buildx build` command, `-f week-4/day-1/ecr-pipeline/Dockerfile` selects the Dockerfile, and the final `week-4/day-1/ecr-pipeline` argument selects the build context. That context contains `app.py` and `requirements.txt`, which the Dockerfile copies. This is the specific reason the paths work. The workflow's successful build is also evidence that these paths worked in that run.

**Status:** Answered; workflow selection correct, Docker path reasoning partly complete.

## Question 2 — Follow the AWS login

Before Docker can push, the workflow runs `configure-aws-credentials` and then `amazon-ecr-login`. In simple words, what does each step obtain, and which one asks GitHub for an OIDC token?

**Your answer:** “configure-aws-credentials obtain the temporary token from AWS. amazon-ecr-login connects the docker with ECR on AWS. OIDC token from Github is requested on 'Configure AWS Credentials Using OIDC' step.”

**Feedback:** You correctly placed the GitHub OIDC token request in `configure-aws-credentials` and recognized that `amazon-ecr-login` connects Docker to ECR. The AWS result is more specifically **temporary AWS credentials** (an access key ID, secret access key, and session token), rather than another OIDC token. `amazon-ecr-login` uses those credentials to request an ECR login password, then logs Docker in. The two steps obtain different credentials for different purposes.

**Status:** Answered; sequence understood, credential types need a small correction.

## Question 3 — Diagnose two failures

Suppose `Configure AWS Credentials Using OIDC` fails with `Not authorized to perform sts:AssumeRoleWithWebIdentity`. On another run, that step passes but `Login To Amazon ECR` fails with `ecr:GetAuthorizationToken` denied. Which AWS check failed in each case? Name the first place you would inspect for each one.

**Your answer:** “For `sts:AssumeRoleWithWebIdentity`, I would check the aud and sub of the trust-policy to see if they match what Github sends to AWS. For `ecr:GetAuthorizationToken`, It could be region mismatch. AWS doesn't allow cross-region.”

**Feedback:** Correct first check: compare the token's actual `aud` and `sub` with the *live IAM role trust policy* (and confirm the provider and role ARN). In this project's first failed run, `sub` was the mismatch. The Region suggestion also matches this project's second failed run: the workflow requested ECR access in `ap-southeast-1` while the project used `ap-southeast-2`, and the error named an explicit service control policy deny. The general rule needs care: ECR tokens are Region-specific, but an `ecr:GetAuthorizationToken` denial can also come from missing role permission or another explicit deny. Inspect the exact error, assumed role, and configured Region before concluding the cause. “AWS doesn't allow cross-region” is too broad; this was a project policy restriction, not a universal AWS rule.

**Status:** Answered; both project failures recognized, general ECR denial causes need nuance.

## Question 4 — Change the local AWS user's key

Suppose the access key for your local IAM user `ericlimmm115` is deactivated tonight. Tomorrow, a commit to `main` starts this GitHub workflow. Would that change alone stop the workflow from pushing to ECR? Explain which AWS identity the workflow uses.

**Your answer:** “It wouldn't affect the current workflow with OIDC. Workflow is using a AWS role to get temporary token, that is not dependent on Access key or secret keys.”

**Feedback:** Correct: the workflow assumes `github-actions-ecr-role` through OIDC, so deactivating the local IAM user's access key alone does not stop it. AWS returns temporary **credentials** for that role (access key ID, secret access key, and session token); calling the result a “temporary token” is understandable, but “temporary credentials” distinguishes it from the GitHub OIDC token and the ECR login password. Other dependencies, such as a changed trust policy, role permissions, or ECR access policy, could still stop a later run.

**Status:** Answered; role independence understood, credential wording refined.

## Question 5 — Who can use the role?

The current trust policy allows this repository's `main` branch. Someone starts the workflow manually from a different branch, `dev`. Would the same role assumption succeed? Point to the trust-policy value that decides. Then explain one way a malicious change on `main` could still misuse the role.

**Your answer so far:** “It would not work because sub in trust-policy.json says `repo:ThaungThanHan@49096143/devops-for-developers@1457264632:ref:refs/heads/main` for main branch only.”

**Feedback:** Correct. The exact `sub` condition names `refs/heads/main`, so a run from `dev` would not match it. The second part of the question—what a malicious change on `main` could do—is still unanswered. This is not yet evidence that the risk part is understood or misunderstood.

**Follow-up answer:** “if role has too board permissions, it could do other AWS functions harmful”

**Feedback:** Correct risk. A malicious change on `main` could add or alter a workflow step that runs after AWS credentials are issued. That step would use the assumed role's temporary credentials. If the role allows broad AWS actions, the step could do more than push to the intended ECR repository. The trust policy confirms the repository and branch, but does not judge whether the code on that branch is safe.

**Status:** Answered; branch restriction and broad-permission risk understood.

## Assessment summary

**Demonstrated strengths:** Identified the active monorepo workflow; traced OIDC role assumption and ECR login in the right order; correctly found the `sub` mismatch and this project's Region-related ECR denial; explained why the local IAM user's access key is not used by the workflow; recognized that the trust policy restricts the role to `main` and that broad role permissions increase the impact of malicious code.

**Points to keep practicing:** Separate the workflow trigger path from Dockerfile/build-context paths. Use distinct names for the GitHub OIDC token, temporary AWS role credentials, and ECR login password. For an ECR denial, read the exact error before concluding it is a Region problem; missing role permission or another policy denial is also possible.

**Evidence and limits:** These were verbal, source-grounded answers with feedback. They show understanding of this workflow, not independently verified ability to configure or debug a new pipeline. No practical change was requested or performed as part of this assessment. The first question's path reasoning needed correction, and the last question needed one follow-up prompt.

**Suggested next practice:** Without changing AWS, choose a hypothetical failure at either `configure-aws-credentials`, `amazon-ecr-login`, or `docker buildx build` and state which file or log line you would inspect first and why.
