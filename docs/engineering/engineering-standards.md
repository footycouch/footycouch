# Engineering Standards

Status: **draft for owner review** (issue #12, milestone v0.0.0 - Documentation). Inputs: approved vision (#1, PR #14) and draft documents #4, #7, #8 and #11. Several practices follow [orang-gaboets/octostate](https://github.com/orang-gaboets/octostate), noted where they do. v0.1.0 - Repository Maintainability implements the approved tooling and policies.

## Code standards

| Area | Standard |
| --- | --- |
| Rust | `rustfmt` with default settings; `clippy` with `-D warnings` in CI; no `unsafe` without an ADR; errors as typed enums per module (`thiserror`) mapped to API errors in `http`; no `unwrap`/`expect` outside tests and startup |
| Frontend | TypeScript `strict`; ESLint with the React and accessibility plugins; Prettier for formatting; the generated API client is never edited by hand |
| SQL | Migrations only through SQLx; parameterised queries only (NFR-23); every migration reviewed with its rollback note |
| General | Deterministic output and stable ordering; no secrets in code, tests or logs (NFR-26); comments explain why, not what |

## Branches, commits and pull requests

- **Branch names:** `feat/`, `fix/`, `docs/`, `test/`, `refactor/`, `ci/`, `chore/` plus a short description (as in octostate's CONTRIBUTING).
- **Commits and PR titles:** Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `perf:`, `ci:`, `chore:`), optionally scoped (`feat(game):`). The squash-merged title is what Release Please reads, so the PR title must be accurate.
- **PR content:**
  - what changed and why
  - linked issues (`Closes #n`)
  - the requirement IDs affected
  - the tests and validation run
  - screenshots for UI
  - compatibility and security notes
- **Metadata:** every issue and PR gets existing labels (an `area:` label, a `type:` or category label, and a `priority:` label for issues), the milestone where it applies, and an assignee. After creating, read the fields back and report any that couldn't be set (as in octostate #424).
- **Size:** one coherent change per PR. Stacked PRs are allowed when a change depends on an unmerged one; the base branch says so.

## Review and merge

- One author and one independent human reviewer per documentation PR. Hansen and Ferdinand review each other's work. The author can't approve their own PR.
- Agreed decisions are recorded in the document; formal approval is the pull-request review. Disagreements are resolved before merge. Ferdinand retains product-owner responsibility for fundamental product direction; that responsibility still requires the independent review.
- All required checks pass (#11). Unresolved review threads block merge.
- Squash merge only, so `main` has one Conventional Commit per PR. Branches are deleted after merge.
- Significant decisions (stack, architecture, data, security, licensing, money) need the owner's explicit approval in the PR or issue, recorded as an ADR when lasting.

## Releases

- **Release Please** (as in octostate) opens and maintains a release PR from Conventional Commits; merging it tags the release and writes `CHANGELOG.md`. Nobody edits versions or changelogs by hand.
- **Semantic Versioning.** Pre-1.0 (`0.y.z`) while the milestones `v0.0.0` to `v0.3.0` run; `feat` bumps minor and `fix` bumps patch before 1.0.
- **Monorepo versioning:** proposed as **one version for the whole repository** while the backend and frontend ship together. Separate per-package versions (Release Please manifest mode) only if they start shipping independently.
- **Deployment:** none until after the MVP (#1). Releases are tags and changelogs only.

## Release credential: a FootyCouch-owned GitHub App (evaluation)

The preferred approach is a dedicated GitHub App owned by the `footycouch` organization, used only by the release workflow. **Not created yet**; creating it needs owner approval.

| Option | For | Against |
| --- | --- | --- |
| **Dedicated GitHub App (preferred)** | Short-lived installation tokens (one hour) minted per run with `actions/create-github-app-token`; not tied to a person; permissions scoped to this repository; release PRs it opens trigger CI, unlike `GITHUB_TOKEN` | A private key to store and rotate; setup by an org owner |
| `GITHUB_TOKEN` | No setup | PRs and tags it creates don't trigger other workflows, so release PRs miss CI |
| Personal access token | Simple | Tied to one person; long-lived; broad scopes; leaves with that person |

**Minimum App permissions (proposed):** repository Contents read and write (tags, changelog), Pull requests read and write (release PR), Metadata read. No organization permissions. Installed on the `footycouch` repository only.

**Secret handling:** the App ID is a repository variable; the private key is a repository secret available only to the release workflow (in a protected environment that only runs from `main`). Rotate the key at least yearly and immediately if exposure is suspected; revoke old keys after rotation. Octostate's release workflow follows the same pattern, preferring an App token and falling back to `GITHUB_TOKEN`.

## CI/CD

Required checks on every PR are listed in [testing strategy](testing-strategy.md#required-pr-checks-merge-gates). Additionally:
- Build verification of the backend binary and the frontend bundle on every PR.
- `main` runs the same checks after merge; a red `main` is fixed before other merges.
- The release workflow runs only from `main`, after Release Please's PR merges.

## Dependencies and supply chain

- **Dependabot** for Cargo, npm (pnpm) and GitHub Actions, weekly, grouped per ecosystem (as in octostate).
- **Vulnerability scanning:** `cargo audit` (or `cargo deny` for licences and advisories) and `pnpm audit` on every PR; GitHub's dependency graph alerts enabled. A high or critical advisory blocks merge unless the owner accepts a documented exception.
- **Licences:** permissive licences only (MIT, Apache-2.0, BSD, ISC, MPL-2.0 by approval); checked by `cargo deny`.
- **Actions pinned to full commit SHAs** with the version in a comment (as octostate does, for example `actions/checkout@<sha> # v7.0.1`); Dependabot updates the pins.
- **Least-privilege workflow permissions:** every workflow declares `permissions:` at the top with `contents: read` by default, and grants more only to the job that needs it.
- Lockfiles (`Cargo.lock`, `pnpm-lock.yaml`) are committed.

## Repository governance

Sized for a two-person team:
- **Branch protection on `main`** (ruleset): PRs required, one independent human approving review, required checks, linear history, no force pushes or deletion.
- **CODEOWNERS:** Hansen and Ferdinand own everything; `docs/adr/` and release configuration need the product owner. Documentation PRs still need the other person as independent reviewer.
- **Issue templates:** bug, feature, task and research, each prompting for labels, milestone and acceptance criteria. **PR template** with the checklist from "Branches, commits and pull requests".
- **Labels:** the existing `area:`, `type:` and `priority:` sets; no new labels without the owner.

## AI-assisted development

- AI tools (including Codex and Claude) may write code, tests and docs. The person who opens the PR is accountable: they understand it, ran the validation, and can maintain it (as in octostate's CONTRIBUTING).
- An `AGENTS.md` at the root gives agents the repository map, commands, invariants and links to these standards, kept short and pointing to the authoritative docs.
- Agents follow the same branch, commit, PR and metadata rules, never push to `main`, never merge, never create labels, milestones or credentials, and never commit secrets or session links.
- Significant decisions proposed by an agent need human owner approval before they bind.
- Automated AI review comments are input, not approval; a human review is still required.

## Documentation conventions

- `README.md`: what FootyCouch is, how to run it locally, and links to docs.
- `CONTRIBUTING.md`: the workflow above in short form, linking here.
- `docs/product/`, `docs/architecture/`, `docs/engineering/`, `docs/research/`, `docs/api/`: as established in v0.0.0.
- **ADRs** in `docs/adr/NNNN-title.md`: status (Proposed, Accepted, Superseded by NNNN), date, context, decision, consequences, alternatives. Accepted ADRs are never edited in substance; a new ADR supersedes them.
- Docs change in the same PR as the behaviour they describe.

## Decisions requiring owner approval

1. Creating the release GitHub App and its permissions.
2. One repository version (proposed) versus per-package versions.
3. Code owners. The approved vision already requires one author and one independent human reviewer per documentation PR, with Hansen and Ferdinand reviewing each other.
4. The vulnerability-exception process and licence allow-list.
5. Squash-only merging.
