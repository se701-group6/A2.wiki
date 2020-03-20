# CI Workflows
## Frontend Build Check

A workflow has been created that ensures the frontend code passes style checks (with ESLint) and builds successfully. It is configured to run when PRs are made that include changes to the frontend source code.

The definition for the workflow can be found in [.github/workflows/webapp-test.yml](https://github.com/SOFTENG701G1/A1/blob/master/.github/workflows/webapp-test.yml)

## Backend Unit Tests

Another workflow runs unit tests for the backend. Currently this is just `server/src/test_db.py`. The workflow runs when PRs are made that make changes to backend source code.

Definition: [.github/workflows/backend-test.yml](https://github.com/SOFTENG701G1/A1/blob/master/.github/workflows)

# Deployment

//TODO finish this whole thing

## Overview

A rudimentary deployment configuration/pipeline has been set up using:
 * Docker
 * GitHub Actions & GitHub Releases
 * Amazon ECR & Amazon ECS

## Docker
[What's docker?](https://www.docker.com/resources/what-container)

## Amazon ECR
[What's ECR?](https://aws.amazon.com/ecr/)

## Amazon ECS
[What's ECS?](https://aws.amazon.com/ecs/)

## GitHub Actions Workflow (where it all comes together)