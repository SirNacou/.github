# .github Repository

This is a special `.github` repository that provides **default community health files and templates** for all repositories in this account.

## What This Does

GitHub automatically uses the files in this repository as defaults for any repository that doesn't have its own versions of these files. This allows you to maintain consistent templates and guidelines across all your projects without duplicating files.

## What's Included

### Issue Templates

Located in `ISSUE_TEMPLATE/`:

- **Bug Report** (`bug_report.yml`) - Report bugs and unexpected behavior
- **Feature Request** (`feature_request.yml`) - Suggest new features or enhancements  
- **Question** (`question.yml`) - Ask questions or request help
- **Config** (`config.yml`) - Disables blank issues to enforce template usage

### Pull Request Template

- **pull_request_template.md** - Standard PR template with description, type of change, testing checklist, and more

### Community Health Files

- **CONTRIBUTING.md** - Guidelines for contributing to projects, including setup instructions for C#, Go, Rust, and TypeScript projects

### Label System

- **labels.yml** - Standardized label definitions (~40 labels) organized into categories
- **Workflows**:
  - `sync-labels.yml` - Automatically syncs labels to all repositories when `labels.yml` changes
  - `auto-labeler.yml` - Automatically labels pull requests based on file changes
- **labeler.yml** - Configuration for auto-labeling PRs

#### Label Categories

1. **Type Labels** - bug, feature, enhancement, documentation, refactor, performance, security
2. **Technology Labels** - csharp, go, rust, typescript, frontend, backend, database, devops
3. **Priority Labels** - priority: critical/high/medium/low
4. **Status Labels** - status: in-progress/blocked/needs-review/on-hold, wontfix, duplicate
5. **Size Labels** - size: xs/small/medium/large/xl (effort estimation)
6. **Community Labels** - good first issue, help wanted, question, discussion

#### How Labels Work

- **Automatic Sync**: Labels are automatically synced to all your repositories when you push changes to `labels.yml`
- **Auto-Labeling**: Pull requests are automatically labeled based on changed files:
  - `*.cs` files → `csharp` label
  - `*.go` files → `go` label
  - `*.rs` files → `rust` label
  - `*.ts`/`*.tsx` files → `typescript` label
  - Files in `frontend/` → `frontend` label
  - Files in `backend/` → `backend` label
  - `Dockerfile` or `.github/workflows/` → `devops` label
  - `*.md` or `docs/` → `documentation` label

## How It Works

1. This repository **must be public** for templates to apply to your other repositories
2. When someone creates an issue or PR in a repository without its own templates, GitHub will use the templates from this `.github` repository
3. Individual repositories can override these defaults by creating their own `.github/` directory with custom templates

## Repository Priority

GitHub looks for files in this order:

1. The repository's own `.github` folder
2. The repository's root directory  
3. The repository's `docs` folder
4. This default `.github` repository (same priority order)

If a repository has ANY files in its own `.github/ISSUE_TEMPLATE` folder (even just one template), GitHub will NOT use the default templates from this repository for that repo.

## Technologies Supported

These templates are designed for projects using:

- C# / .NET
- Go
- Rust
- TypeScript / JavaScript
- General CLI tools and microservices

## Customization

To customize templates for a specific repository, create its own `.github/` directory with the files you want to override. The rest will still fall back to these defaults.

## References

- [GitHub Docs: Creating default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [GitHub Docs: About issue and pull request templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/about-issue-and-pull-request-templates)
