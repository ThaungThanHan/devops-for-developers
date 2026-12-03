# Assess: ECR pipeline flow

**Topic:** The monorepo workflow for `week-4/day-1/ecr-pipeline`, OIDC authentication, Docker build, and ECR publishing.

**How to use this assessment:** Answer one question at a time in your own words. You may inspect the repository files and use normal developer tools. I will compare each answer with the current source, give feedback, and then ask the next question. This record contains no answer key.

**Source for this activity:** [Top-level workflow](../../../../.github/workflows/ecr-pipeline-oidc.yml), [Dockerfile](../Dockerfile), and [OIDC lesson](002-oidc-for-ecr.md). The assessment uses the files as they exist when each answer is reviewed.

## Question 1 — Trace the first build

Suppose you push a change to `week-4/day-1/ecr-pipeline/app.py` on `main`. Which workflow file will GitHub run for this monorepo? In its current `docker buildx build` command, where will Docker look for the Dockerfile and build context? Assuming AWS authentication and ECR permissions succeed, do those paths let Docker build this app? Explain your reasoning from the workflow.

**Status:** Awaiting learner response.
