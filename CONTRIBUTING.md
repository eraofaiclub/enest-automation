# Contributing to ENEST Automation

## Branching Strategy

We use a **trunk-based** workflow with `main` as the single source of truth.

### Branch Naming

| Prefix       | Purpose                        | Example                          |
|------------- |------------------------------- |--------------------------------- |
| `feature/`   | New functionality              | `feature/blog-publisher`         |
| `fix/`       | Bug fixes                      | `fix/shopify-auth-timeout`       |
| `chore/`     | Maintenance, deps, CI          | `chore/update-dependencies`      |
| `docs/`      | Documentation only             | `docs/add-api-reference`         |
| `refactor/`  | Code restructuring, no behavior change | `refactor/extract-search-module` |

### Rules

- All work happens on feature branches off `main`.
- Direct pushes to `main` are **not allowed** — all changes go through Pull Requests.
- Keep branches short-lived (ideally < 3 days).

## Commit Message Format

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <short description>

<optional body>

<optional footer>
```

### Types

| Type         | When to use                              |
|------------- |----------------------------------------- |
| `feat`       | A new feature                            |
| `fix`        | A bug fix                                |
| `docs`       | Documentation changes only               |
| `chore`      | Build, CI, deps, tooling                 |
| `refactor`   | Code change that neither fixes nor adds  |
| `test`       | Adding or updating tests                 |
| `perf`       | Performance improvements                 |

### Examples

```
feat(blog): add Shopify blog publishing script
fix(outreach): handle rate limit on email API
chore: upgrade Node to v20
```

## Pull Request Process

1. **Create a branch** from `main` using the naming convention above.
2. **Make small, focused commits** — one logical change per commit.
3. **Push your branch** and open a PR against `main`.
4. **PR title** should follow the commit message format (e.g. `feat(blog): add publishing pipeline`).
5. **Description** should include:
   - What changed and why
   - How to test
   - Any related issues or tasks
6. **Request review** — at least one approval is required before merging.
7. **Merge via squash-and-merge** to keep `main` history clean.
8. **Delete the branch** after merging.

## Keeping Your Branch Up to Date

```bash
# From your feature branch:
git fetch origin
git rebase origin/main

# If conflicts arise, resolve them, then:
git rebase --continue
git push --force-with-lease
```

Prefer `rebase` over `merge` to maintain a linear history.

## Code Review Guidelines

- Review for correctness, clarity, and completeness.
- Be constructive — suggest improvements, don't just point out problems.
- Approve only when you're confident the change is production-ready.
