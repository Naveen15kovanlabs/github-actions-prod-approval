# GitHub Actions - Production Approval Protection

## Objective

Implement production protection using GitHub CODEOWNERS,
branch protection rules, and GitHub Environment approvals.

## Features

- Production configuration ownership using CODEOWNERS.
- Required code owner approval for production PRs.
- GitHub branch protection.
- GitHub Actions configuration validation.
- Production deployment using GitHub Environments.
- Manual production deployment approval.

## Project Structure

```text
.github/
  CODEOWNERS
  workflows/
    deploy.yml

envs/
  dev/
    config.yaml
  staging/
    config.yaml
  prod/
    config.yaml
```

## Approval Flow

1. Developer creates a pull request.
2. Production code owner reviews production changes.
3. Required PR approvals are completed.
4. Changes are merged into main.
5. GitHub Actions validates configurations.
6. Production deployment waits for environment approval.
7. Authorized reviewer approves the deployment.
8. Deployment simulation runs.

## Important

This project demonstrates approval controls.
It does not deploy an actual application.
