# Contributing to XP Portfolio

Thank you for your interest in contributing to XP Portfolio!

This document defines the contribution workflow and Git conventions used throughout the project.

## 1. Branching strategy

XP Portfolio follows a simplified GitFlow branching strategy.

### Permanent branches

| Branch | Purpose |
| --- | --- |
| `main` | Stable releases and production deployment |
| `dev` | Integration and ongoing development |

Both branches are protected. Changes must be submitted through pull requests.

### Temporary branches

All regular development branches must originate from `dev` and target `dev` through a pull request.

| Prefix | Purpose |
| --- | --- |
| `feature/` | New features and enhancements |
| `fix/` | Bug fixes |
| `chore/` | Maintenance and configuration |
| `docs/` | Documentation changes |
| `refactor/` | Code restructuring |
| `test/` | Test additions and improvements |
| `hotfix/` | Critical production fixes |

Hotfix branches originate from `main`. Their changes must also be integrated into `dev`.

Temporary branches should be deleted after merging.

## 2. Branch naming conventions

Branch names must follow this format:

```
<type>/<issue-number>-<short-description>
```

Branch names must:

- Be written in English.
- Use lowercase characters.
- Separate words with hyphens.
- Include the associated GitHub issue number.
- Use a supported branch prefix.
- Remain short and descriptive.

### Examples

```
feature/12-start-menu
fix/13-taskbar-overflow
chore/4-github-actions
docs/2-contribution-guidelines
refactor/21-window-manager
test/25-desktop-components
hotfix/30-production-crash
```

## 3. Commit conventions

XP Portfolio follows the [Conventional Commits](https://www.conventionalcommits.org/) specification.

Commit messages must follow this format:

```
<type>(<optional-scope>): <description>
```

### Supported commit types

| Type | Purpose |
| --- | --- |
| `feat` | New functionality |
| `fix` | Bug fixes |
| `docs` | Documentation changes |
| `style` | Formatting changes without behavioral changes |
| `refactor` | Code restructuring |
| `perf` | Performance improvements |
| `test` | Test additions or updates |
| `build` | Build system and dependency changes |
| `ci` | Continuous integration changes |
| `chore` | General maintenance |
| `revert` | Reverting previous changes |

### Examples

```
feat(start-menu): implement menu layout
fix(taskbar): prevent icon overflow
docs: update contribution guidelines
ci: configure pull request validation
chore: configure editorconfig
test(window-manager): add focus tests
```

Commit messages must be written in English, remain concise and use the imperative mood.

Breaking changes must be identified using `!` or a `BREAKING CHANGE` footer.

## 4. Development workflow

### Step 1 — Select an issue

Choose an existing issue from the GitHub project board.

Ensure that the issue is ready for development and move it to `In progress` when starting work.

### Step 2 — Create a branch

Update your local development branch:

```bash
git switch dev
git pull --ff-only origin dev
```

Create a dedicated working branch:

```bash
git switch -c feature/12-start-menu
```

### Step 3 — Implement changes

Keep changes focused on the associated issue.

Avoid unrelated modifications and commit logical units of work.

```bash
git add .
git commit -m "feat(start-menu): implement menu layout"
```

### Step 4 — Push changes

```bash
git push -u origin feature/12-start-menu
```

### Step 5 — Open a pull request

Create a pull request targeting `dev`.

The pull request must:

- Follow Conventional Commits title conventions.
- Reference the associated issue.
- Describe the implemented changes.
- Include relevant testing information.
- Pass all required automated checks.
- Resolve outstanding review conversations.

Move the associated issue to `In review` when the pull request is ready for review.

Use GitHub closing keywords when appropriate for the repository's default branch. Otherwise, reference the issue explicitly and close it after integration.

## 5. Merge strategy

| Source | Target | Merge method |
| --- | --- | --- |
| Working branch | `dev` | Squash and merge |
| `dev` | `main` | Merge commit |
| Hotfix branch | `main` | Merge commit |

Squash merging keeps the development history concise by grouping the commits of a pull request into a single commit.

Release merge commits preserve the shared history between permanent branches.

Direct pushes to protected branches are not permitted.

## 6. Project management

Development is tracked using GitHub Issues, Milestones and GitHub Projects.

The project board uses the following statuses:

| Status | Description |
| --- | --- |
| Backlog | Planned work |
| Ready | Work ready to be started |
| In progress | Active development |
| In review | Changes awaiting validation |
| Done | Completed and integrated work |

Issues are categorized using three label groups:

- `type:` — Nature of the work.
- `priority:` — Importance of the work.
- `area:` — Affected project component.

Contributors should keep their associated issues up to date throughout development.

## 7. Versioning

XP Portfolio follows [Semantic Versioning](https://semver.org/).

Versions use the following format:

```
MAJOR.MINOR.PATCH
```

- **MAJOR:** Incompatible changes to the public API.
- **MINOR:** Backward-compatible functionality.
- **PATCH:** Backward-compatible bug fixes.

During initial development (`0.x.x`), the project may introduce breaking changes as its architecture evolves.

Stable releases are published from `main` and identified using Git tags prefixed with `v`.

## 8. License

By contributing to XP Portfolio, you agree that your contributions will be distributed under the project's MIT license.

See [LICENSE](LICENSE) for more information.