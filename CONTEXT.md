# Context: Gitea to GitHub Automatic Push Mirror Management Using Woodpecker CI

## 1. Project Goal

Build an automated GitHub synchronization workflow based on:

- Gitea as the primary local Git hosting service
- GitHub as an optional public backup / distribution mirror
- Woodpecker CI as the automation execution framework

The goal is to avoid manually configuring Gitea Push Mirror for every repository.

Current manual workflow:

1. Create repository in Gitea
2. Create corresponding repository manually on GitHub
3. Enter Gitea repository settings
4. Configure Push Mirror URL
5. Input GitHub Personal Access Token
6. Repeat for every repository

Target workflow:

1. Create repository in Gitea
2. Add a repository-level CI configuration indicating GitHub synchronization
3. Push code to Gitea
4. Woodpecker CI automatically:
   - checks GitHub repository existence
   - creates GitHub repository if necessary
   - configures Gitea Push Mirror if necessary
5. Future pushes are automatically mirrored by Gitea Push Mirror

---

## 2. Current Environment

### Gitea

Version:

```text
Gitea 1.27.1
built with go1.26.5-X:jsonv2
```

Current installation:

```text
snap package
```

Executable:

```text
/snap/bin/gitea
```

Possible future migration:

Official binary installation:

<https://docs.gitea.com/zh-cn/installation/install-from-binary>

with dedicated system user:

```text
gitea
```

The implementation should avoid depending on snap-specific paths.

### Operating System

Server:

```text
Ubuntu 20.04 LTS
```

### CI

Woodpecker CI will be deployed on the same Ubuntu 20.04 server as Gitea.

Architecture:

```text
Gitea
  |
  | webhook
  v
Woodpecker Server
  |
  v
Woodpecker Agent/Runner
  |
  v
Synchronization Action
```

---

## 3. Final Architecture Decision

### Overall Architecture

```text
Developer PC
  |
  | git push
  v
Gitea
  |
  | webhook
  v
Woodpecker CI
  |
  +-------------------+
  |                   |
  v                   v
GitHub API         Gitea API
  |                   |
  |                   |
Create repo       Configure Push Mirror
                      |
                      v
               GitHub Repository
```

---

## 4. Repository Synchronization Trigger

### Default Behavior

All repositories:

```text
NO synchronization
```

Only repositories explicitly configured will sync.

### Enable Synchronization

A repository must contain:

```text
.woodpecker.yml
```

This file means:

> This repository participates in automation and GitHub synchronization.

Example:

```text
project/
|-- README.md
|-- src/
`-- .woodpecker.yml
```

Repositories without:

```text
.woodpecker.yml
```

will not trigger synchronization.

---

## 5. Synchronization Trigger Timing

Selected mode:

### A. Git push immediately triggers synchronization

Workflow:

```text
git push Gitea
    |
    v
Woodpecker trigger
    |
    v
Synchronization process
    |
    v
GitHub mirror ready
```

---

## 6. Synchronization Logic

Every push should verify mirror state.

Selected strategy:

### Check and ensure mirror exists every push

For every triggered synchronization:

1. Receive repository information from Woodpecker.
2. Query GitHub API.
3. Check whether GitHub repository exists.
4. If the GitHub repository does not exist, create it automatically.
5. Query Gitea API.
6. Check whether Push Mirror exists.
7. If the Push Mirror is missing, create it automatically.
8. Exit successfully.

The system should be idempotent:

Running synchronization repeatedly must not create duplicates or corrupt configuration.

---

## 7. GitHub Repository Rules

### Target Account

Fixed personal GitHub account.

Example:

```text
Gitea:
user/project

GitHub:
github_username/project
```

No multi-account or organization support is required initially.

### Repository Name

Default:

Same as Gitea repository name.

Example:

```text
Gitea:
px4-tools

GitHub:
github_username/px4-tools
```

### Visibility

Controlled by repository configuration.

Default:

Public.

Example configuration:

```yaml
github:
  enabled: true
  private: false
```

Private repository:

```yaml
github:
  enabled: true
  private: true
```

Default behavior:

```text
private=false
```

---

## 8. Credential Management

Credentials must NOT be stored in repository files.

Required secrets:

### GitHub

Personal Access Token:

Example:

```text
github_pat_xxxxxxxxx
```

Stored using:

```text
Local credential file on the server:
~/.config/gitea-push-github/gitea-push-github.env (mode 600)
```

Mounted read-only into pipeline containers at:

```text
/run/secrets/gitea-push-github/gitea-push-github.env
```

Optional fallback:

```text
Woodpecker Secrets (environment variables)
```

Not stored:

- in `.woodpecker.yml`
- in source code
- in Git repository

### Gitea

Required:

Gitea API Token

Stored using:

```text
Local credential file on the server (same file as above)
```

Optional fallback:

```text
Woodpecker Secret (environment variable)
```

---

## 9. Synchronization Implementation Principle

Do NOT implement:

- long-running custom daemon
- custom Git server
- custom mirror service

Use Woodpecker CI for:

- triggering
- execution lifecycle
- logs
- secrets management

Custom code should only implement:

> GitHub mirror provisioning logic

Expected custom logic:

```text
Input:
repository name
repository owner

Actions:
1. GitHub API: check repository
2. GitHub API: create repository if missing
3. Gitea API: check push mirror
4. Gitea API: create push mirror if missing

Output:
success/failure
```

---

## 10. Expected Repository CI Configuration

Initial target:

Minimal repository configuration.

Example:

```yaml
steps:
  - name: github-sync
    image: sync-tool-image
    commands:
      - sync-github-mirror
```

The synchronization implementation should be centralized.

Do not put:

- GitHub token
- API logic
- mirror URL generation

inside every repository.

---

## 11. Future Extension Possibilities

Possible future features:

### More Configuration

Example:

```text
.github-sync.yml
```

or extension of:

```text
.woodpecker.yml
```

Example:

```yaml
github:
  enabled: true
  private: false
```

Possible future:

- GitHub Release creation
- Docker image publishing
- PX4 firmware build
- ROS build verification
- Automated deployment

The design should keep these extensions possible.

---

## 12. Design Philosophy

Follow these principles:

1. Prefer mature existing systems over custom daemons.
2. Custom code should only be glue logic.
3. CI system manages:
   - execution
   - lifecycle
   - secrets
   - logs
4. Gitea remains the primary repository.
5. GitHub is a controlled external mirror.
6. Synchronization should be declarative: repository configuration determines behavior.

---

## 13. Implementation Tasks

Future implementation should include:

### Phase 1

Deploy:

- Woodpecker Server
- Woodpecker Agent

Integrate with:

- Gitea OAuth
- Gitea webhook

### Phase 2

Create synchronization action.

Functions:

- GitHub repository existence check
- GitHub repository creation
- Gitea Push Mirror creation
- error handling
- logging

### Phase 3

Test cases:

- New Gitea repository
- Existing GitHub repository
- Existing mirror
- Deleted mirror recovery
- Public/private repository creation

---

## 14. Solution Refinements (2026-08-18)

The original plan above is kept as-is for historical context. The following refinements were applied to the implementation (code/config/docs; deployment is pending testing):

### 14.1 Provisioning: auto-inject `.woodpecker.yml` into repositories that lack it

- New tool `provision/add_woodpecker_yml.py` scans a Gitea owner's repositories via the Gitea API and creates `.woodpecker.yml` (from `templates/woodpecker.yml`) in every repository that does not already have one.
- Idempotent: existing files are skipped; empty/archived/mirror repositories are skipped.
- Supports `--dry-run`, `--owner`, `--repo`, `--exclude`, and template placeholder substitution (`{{SYNC_IMAGE}}`, `{{SECRETS_MOUNT}}`).

### 14.2 Safe defaults: no sync by default, private by default

- The injected `.woodpecker.yml` does **not** sync by default. The pipeline step always runs but the sync tool exits 0 immediately unless the repository root contains `.github-sync.yml` with `github.enabled: true` (see `examples/github-sync.yml`).
- When a GitHub repository is created, it is **private by default** (`github.private` defaults to `true`); set `github.private: false` to create it public.

### 14.3 Credentials live in a local file, never in repositories

- GitHub PAT and Gitea API Token are stored only in `~/.config/gitea-push-github/gitea-push-github.env` (mode 600) on the server.
- Pipeline steps mount that file read-only into `/run/secrets/gitea-push-github/`, and the sync tool reads credentials from it (Woodpecker Secrets / environment variables remain an optional fallback).
- `.gitignore` now ignores `*.env` / `.env` to prevent accidental commits.

### 14.4 Tests

- `tests/test_sync.py` and `tests/test_provision.py` cover credential loading, config parsing (incl. built-in minimal YAML fallback), private-by-default creation, idempotent skip paths, and provisioning behavior with mocked HTTP. Run with `python3 -m unittest discover -s tests`.

## 15. Architecture Revision: no-CI (2026-08-18)

Following a research review, the architecture was simplified further on branch `no-ci`: **all CI/CD components were removed** (no Woodpecker server/agent, no Gitea Actions runner). The design now relies entirely on official platform capabilities plus one idempotent script.

### 15.1 What changed

- **Removed**: `deploy/docker-compose.yml` (Woodpecker stack), `provision/` injection tool, `templates/woodpecker.yml`, root `.woodpecker.yml`, `sync/Dockerfile`.
- **Kept as the sync backbone**: Gitea native Push Mirror with `sync_on_commit=true` + periodic fallback (`8h0m0s`). Once configured, every push is mirrored instantly by Gitea itself, with no external service.
- **New single entry point** `sync/gitea_github_sync.py` supports two modes:
  - scan-all (`--repo-owner` only) for cron-based periodic idempotent reconciliation;
  - single-repo (`--repo-name`) for post-receive hooks.
- **Per-repo config** `.github-sync.yml` is read through the Gitea API (base64 contents endpoint) when no local `--config` is given. Missing file or `enabled != true` → skip (default no-sync). `private` defaults to `true`.
- **Credentials** remain in the local file `~/.config/gitea-push-github/gitea-push-github.env` (mode 600); never stored in repositories.
- **New templates**: `templates/post-receive.sh` (Gitea post-receive hook) and `examples/crontab.txt`.

### 15.2 Rationale

GitHub does not support creating repositories on push, so a small idempotent "ensure" step is unavoidable; however the continuous sync needs no CI at all. A cron scan or a post-receive hook (both official capabilities) is sufficient and simpler to operate than a CI system.

## 16. State Machine Refinement (2026-08-20)

- Per-repo config `github.enabled: true/false` replaced by `github.state` (default `disable`, equivalent to `remove`).
- Valid states:
  - `enable` — create GitHub repo if missing + ensure/keep Gitea Push Mirror;
  - `suspend` — delete the Gitea Push Mirror pointing to the managed GitHub repo, keep the GitHub repo (stop updating);
  - `remove` / `disable` — no-op: never create nor delete GitHub repo / Push Mirror.
- Illegal `state` value → error, exit code 1. Missing config file → default `disable`, no error, existing push mirror untouched.
- Push mirror deletion uses Gitea `DELETE /repos/{owner}/{repo}/push_mirrors/{name}` keyed by `remote_name`, matched only against the exact managed `remote_address`.
- In `enable` state the script also reconciles GitHub repo visibility: existing repo is `PATCH`ed to the configured `private` value (public→private is automatic; private→public requires explicit `private: false` and logs a warning).
- Safety: scan-all mode ignores local `--config` (each repo config read via Gitea API) to prevent one config from affecting all repos; added `--dry-run` to preview changes before any mutation.

(Superseded by sections 21 and 22: `remove` is now destructive, `disable` equals `suspend`, and missing config defaults to `disable`.)

## 17. Multi-branch Consistency and README Consolidation (2026-08-20)

- `--config` removed; repo config is always read from the repo-root `.github-sync.yml` via the Gitea API (no other location or filename), because each repo carries its own push policy.
- Multi-branch rule: the push policy executes only when **every branch** has `.github-sync.yml` and their contents are identical (comments ignored); any branch missing or differing → treated as `disable` (no error).
- README consolidated: all deployment and modification steps merged into one chapter “部署与使用”.

## 18. Default Branch Config (2026-08-20)

- New optional `github.default_branch` config: in `enable` state the script reconciles the default branch on **both** Gitea and GitHub via `PATCH /repos/{owner}/{repo}`, combined into the same GitHub PATCH as visibility.
- Empty branch params fall back to the common git default branch names (`main` first, then `master`).
- The target branch must already exist on GitHub (mirror synced) before the GitHub default branch can be set; otherwise skipped with a warning and retried on next run. Gitea side is updated regardless (branch exists locally).
- Current repo `gitea-push-github` config sets `default_branch: no-ci` on both branches.

## 20. Token Expiry Handling (2026-08-20)

- Script validates the GitHub token via `GET /rate_limit` at the start of `enable`; on 401 it removes the matching Gitea Push Mirror, sends an SMTP expiry notice (optional, from `SMTP_*` credentials), leaves GitHub cloud data untouched, and exits 1.
- After the user updates the credentials file, the next run recreates the Push Mirror with the new token (mirror missing → auto create).
- GitHub does not support programmatic PAT creation/renewal; fine-grained tokens expire (max 1 year) and must be regenerated manually on the web.
- SMTP is optional (e.g. QQ mail `smtp.qq.com` 465/587 with authorization code); without it, expiry is only logged.
- The expiry notice is sent **once per expiry period**: a marker file `~/.local/state/gitea-push-github/token_expired` records that it was sent, is skipped on later runs while the token stays invalid, and is cleared automatically once the token becomes valid again.

## 21. Destructive Remove and Disable Alias (2026-12-04)

- `state: remove` is now destructive: delete the exact matching Gitea Push Mirror first (abort on failure, GitHub untouched), then delete the GitHub repo. GitHub 404 counts as success; a 200 whose `full_name` differs from `{owner}/{repo}` aborts with exit 1 (identity guard); DELETE 204/404 counted as success.
- `state: disable` is now an alias of `suspend`: delete the matching Push Mirror only; never create, modify or delete the GitHub repo.
- (Superseded by section 22) Missing config / no `github` section / no `state` briefly yielded the internal `unmanaged` state (no-op); it was removed the same day in favor of defaulting to `disable`.
- (Superseded by section 22) Multi-branch missing/inconsistent config briefly used `unmanaged` too; it now follows the same `disable` path.
- Dev/deploy split: changes are made in `~/gitprojects/gitea-push-github`; `~/gitea-push-github` is pull/deploy only.

## 22. Missing Config Defaults to Disable (2026-12-04)

- The `unmanaged` state is removed: missing `.github-sync.yml`, no `github` section, or no `state` now defaults to `disable` (internal `suspend`), exactly like an explicit `state: disable`. (Superseded by section 23: the config source is now the `sync-config` branch only.)
- `disable` only deletes the exact matching Gitea Push Mirror; it never creates one and never calls GitHub APIs, so the GitHub repo stays untouched.
- Rationale: one mental model — anything not explicitly `enable` is `disable`; the no-op `unmanaged` state added earlier the same day made the default ambiguous and easy to misread.
- `remove` remains the only destructive state, keeping the mirror-first ordering and `full_name` identity guard from section 21.

## 23. Config Moves to Orphan Branch `sync-config` (2026-12-04)

- Repo config is now read **only** from the root `.github-sync.yml` of the orphan branch `sync-config` (`CONFIG_BRANCH`). Code branches are ignored entirely; `gitea_list_branches` was removed and the read costs one Gitea API call.
- Missing branch or missing file → `None` → `disable` (delete the exact matching Push Mirror, keep the GitHub repo), consistent with section 22.
- Rationale: the old all-branches-identical rule effectively demanded the same config on every branch and blocked enabling a repo without copying the file everywhere. The orphan branch decouples config from code history: one root commit, one file, never merged, never checked out for development.
- Trade-offs accepted: Gitea Push Mirror has no branch filter, so `sync-config` (and the config content) is mirrored to GitHub — never put secrets there; the branch is a git oddity (unrelated history, cannot merge normally, empty checkout); on an empty repo pushing it first would make it the default branch, so create it only after the code branch exists.
- Migration order: create `sync-config` with content identical to the old config (old deployed script still requires all branches to match, so adding it is safe) → deploy the new script → remove the stale `.github-sync.yml` from code branches.
- Supersedes the multi-branch consistency rule in section 17 and the multi-branch sentence in section 22.

# End of Context