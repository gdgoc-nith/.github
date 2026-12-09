# Contributing to GDGoC NIT Hamirpur

Thank you for your interest in contributing to **GDGoC NITH**! Every contribution—from fixing a typo to shipping a feature—helps the community learn and build together.

## Contribution Workflow

1. **Find or open an issue:**
   - Look for issues labeled `good first issue` or `help wanted`, or open a new issue before starting large changes so maintainers can align on scope.
2. **Fork the repository:**
   - Click **Fork** on the target repository in `gdgoc-nith`, then clone your fork locally.
3. **Create a feature branch:**
   - Never commit directly to `main`. Use a descriptive branch name:
     ```bash
     git checkout -b feat/short-description
     ```
     Common prefixes: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`.
4. **Make your changes & test locally:**
   - Keep commits focused and verify builds, linters, and tests pass before pushing.
5. **Open a Pull Request:**
   - Push your branch to your fork and open a PR against `main`.
   - Fill out the PR template and link the related issue (e.g., `Closes #12`).
6. **Code Review:**
   - At least **1 approving review** from a maintainer is required before a PR can be merged.
   - Address review feedback by pushing new commits to the same branch.

## Commit Message Style

We recommend [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional scope>): <short summary>
```

Examples:
- `feat(auth): add Google OAuth login flow`
- `fix(navbar): resolve mobile menu overflow`
- `docs(readme): update local setup instructions`
- `chore(deps): bump dependencies`

Common types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`.

## Organization Roles

| Role | Team | Responsibilities |
|---|---|---|
| **Admins** | `@gdgoc-nith/core-admins` | Manage organization settings, member access, teams, and security policies. |
| **Maintainers** | `@gdgoc-nith/maintainers` | Review and merge pull requests, triage issues, and manage releases. |
| **Members** | `@gdgoc-nith/members` | Contribute through forks and pull requests, join discussions, and build projects (no direct pushes to `main`). |

## Code of Conduct

All contributors are expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md). Questions or concerns? Reach out at **gdgocnith@gmail.com**.
