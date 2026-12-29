# Contributing

When contributing to this repository, please first discuss the change you wish to make via issue,
email, or any other method with the owner of this repository before making a change.

## Main Branches

This repository has 3 main working branches, each tied to a separate environment:

- **`develop`** _(Default)_: Base branch for active development. Every contributor must create their feature/working branches from `develop`.
- **`release/stable`**: Branch dedicated to the QA environment.
- **`main`**: Branch dedicated to the production environment.

The required working flow: feature/working -> develop -> release/stable -> main

## Pull Requests & Merge Strategy

- **Working Branches to `develop` (`feature/*` → `develop`)**:
  - **Approval**: Can be merged automatically without requiring approval from another developer.
  - **Merge Type**: **`Squash and merge`**, grouping all commits into a single commit that summarizes the work done. Once the merge is done, the feature branch must be deleted.
- **Between Main Branches**:
  - **Merge Type**: **`Create a merge commit`** (Commit and Merge).
  - **`develop` → `release/stable`**: Requires review and approval from **1 developer** on the team.
  - **`release/stable` → `main`**: Requires review and approval from **2 developers** on the team.

## Hotfix Workflow

- **Direct PR to `main` (`hotfix/*` → `main`)**: Allowed directly into `main`, following the exact same approval and merge requirements as a PR from `release/stable` (**2 developer approvals** and **`Create a merge commit`**).
- **Post-Merge Cleanup & Sync**:
  1. Delete the `hotfix/*` branch once merged.
  2. Sync/align both `release/stable` and `develop` from `main` to propagate the fix across all environments.

## Commit Convention

We follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
Because `develop` uses squash merge, the **PR title** becomes the commit message,
so the PR title must follow this format:

```text
<type>[optional scope]: <description>
```

GitHub appends the PR number `(#N)` automatically when squashing.

### Allowed types

| Type       | Use for                                                 |
| ---------- | ------------------------------------------------------- |
| `feat`     | A new feature                                           |
| `fix`      | A bug fix                                               |
| `docs`     | Documentation only                                      |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test`     | Adding or fixing tests                                  |
| `chore`    | Maintenance tasks                                       |
| `ci`       | CI/CD configuration                                     |

### Valid examples

- `docs: add commit convention to CONTRIBUTING (#21)`
- `feat(ui): add atom components (#25)`
- `refactor: simplify Button component (#31)`

### Invalid examples

- `Reject expired tokens`: missing type.
- `update: stuff`: `update` is not an allowed type.
