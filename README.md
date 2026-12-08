<div class="filament-hidden">

![repos-cli](https://raw.githubusercontent.com/jeffersongoncalves/repos-cli/main/art/jeffersongoncalves-repos-cli.png)

</div>

# repos-cli

> [!WARNING]
> **Abandoned.** repos-cli is replaced by **[repos-rust](https://github.com/jeffersongoncalves/repos-rust)**: the same `repos` command as one native binary, no PHP needed, with the same options and the same saved credentials (`~/.repos-cli/config.json`). Install it with `scoop bucket add repos-rust https://github.com/jeffersongoncalves/repos-rust` then `scoop install repos-rust`, or download it from its [releases](https://github.com/jeffersongoncalves/repos-rust/releases). Run `composer global remove jeffersongoncalves/repos-cli` first so the two `repos` commands don't clash. This repository is archived and gets no more updates.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/jeffersongoncalves)

A multi-host bulk git repository manager. Clone, pull, and list open issues
across hundreds of repos on GitHub, GitLab, and Bitbucket from one terminal
— no more `cd`-ing into 600 folders one at a time.

Built with [Laravel Zero](https://laravel-zero.com) and modeled on the other
CLIs in this monorepo.

<p align="center">
  <a href="https://github.com/jeffersongoncalves/repos-cli/actions"><img src="https://github.com/jeffersongoncalves/repos-cli/actions/workflows/tests.yml/badge.svg" alt="Tests" /></a>
  <a href="https://packagist.org/packages/jeffersongoncalves/repos-cli"><img src="https://img.shields.io/packagist/dt/jeffersongoncalves/repos-cli" alt="Total Downloads" /></a>
  <a href="https://github.com/jeffersongoncalves/repos-cli/blob/main/LICENSE"><img src="https://img.shields.io/github/license/jeffersongoncalves/repos-cli" alt="License" /></a>
  <img src="https://img.shields.io/badge/php-%3E%3D8.3-8892BF" alt="PHP 8.3+" />
</p>

## Install

### Global (recommended)

```bash
composer global require jeffersongoncalves/repos-cli
```

The binary `repos` will be on your `PATH` as long as Composer's global
`vendor/bin` is in it.

### From source

```bash
git clone https://github.com/jeffersongoncalves/repos-cli.git
cd repos-cli
composer install
```

## Usage

### Update

```bash
repos self-update
```

### Authenticate

Clones use your local SSH key, same as any `git clone`. The saved token is
only used for API calls (listing repos, listing issues) — one login per
host you use.

#### GitHub

Device flow (recommended — nothing to create or manage):

```bash
repos auth:github:login --device
```

Opens a verification URL and a short code; approve it in the browser. The
saved token refreshes itself automatically once it expires.

Personal access token instead:

1. [Create a classic token](https://github.com/settings/tokens/new) with the
   `repo` scope (covers repos, issues, and search)
2. `repos auth:github:login` and paste it

#### GitLab

Device flow (recommended):

```bash
repos auth:gitlab:login --device
```

Personal access token instead:

1. GitLab → Settings → [Access Tokens](https://gitlab.com/-/user_settings/personal_access_tokens) → create one with the `read_api` scope
2. `repos auth:gitlab:login` and paste it

#### Bitbucket

No device flow — Bitbucket doesn't support it. API token only:

1. Bitbucket → Personal settings → Security → [API tokens](https://support.atlassian.com/bitbucket-cloud/docs/api-tokens/) → **Create API token with scopes**
2. Name it (e.g. `repos-cli`), select **Bitbucket** as the app, and grant these [permissions](https://support.atlassian.com/bitbucket-cloud/docs/api-token-permissions/) — Write does **not** imply Read, each is separate:

| Scope | Permission | Scope ID |
|-------|-----------|----------|
| User | Read | `read:user:bitbucket` |
| Repositories | Read | `read:repository:bitbucket` |
| Issues | Read | `read:issue:bitbucket` |

User Read is required even though the CLI never reads user data directly —
it's what the login check (`GET /2.0/user`) needs to verify the token.

3. `repos auth:bitbucket:login` — prompts for your **Atlassian account email**
   (not your Bitbucket username) and the token

```bash
repos auth:show

# Confirm every saved credential still works (pings each host's API,
# never prints the token/app password)
repos auth:show --verify
```

Credentials are stored in `~/.repos-cli/config.json` (mode `0600`).

#### Multiple credentials per host

Every `auth:*:login` command takes `--profile=<name>` (default: `default`), so
you can keep more than one credential for the same host — e.g. a personal
GitHub device-flow login alongside a work PAT for an org with OAuth App
restrictions:

```bash
repos auth:github:login --device                       # profile "default"
repos auth:github:login --profile=work                  # a second, separate token

repos clone acme --host=github --profile=work --path=~/code/acme
repos issues acme --host=github --profile=work
```

`repos auth:show` lists every profile per host. Commands that hit a host's
API (`clone` for bulk owner/org clones, `issues`) accept `--profile=`; it
defaults to `default` when omitted.

### Clone

```bash
# Single repo (URL, or owner/repo with --host)
repos clone git@github.com:acme/widgets.git
repos clone acme/widgets --host=github

# Bulk-clone every repo of an owner/org. Already-cloned repos are pulled
# instead of re-cloned, so re-running this is how you "update everything".
repos clone acme --host=github --path=~/code/acme
```

Submodules are cloned recursively (`git clone --recurse-submodules`).

### Pull

```bash
# git pull --all --recurse-submodules on every repo found one level under a folder
repos pull ~/code/acme
```

### Issues

```bash
# Single repo
repos issues acme/widgets --host=github

# Every repo of an owner/org
# (GitHub: one search API call. GitLab/Bitbucket: looped per repo.)
repos issues acme --host=github
```

### Audit (GitHub)

Hygiene report for every repo of an owner — run it from the folder that holds your clones:

```bash
cd ~/code/acme
repos audit acme --automerge-template=~/templates/dependabot-auto-merge.yml
```

| Check | Flags a repo when |
|-------|-------------------|
| `clone` | there's no clone of it under `--path` (default: current directory) |
| `website` | its website points to packagist.org |
| `description` | the description is empty |
| `branch` | the default branch isn't the highest `N.x` branch (multi-branch packages) or `main` |
| `dependabot` | `.github/dependabot.yml` is missing |
| `automerge` | `dependabot-auto-merge.yml` differs from `--automerge-template` (skipped without it) |
| `ci` | a push-triggered workflow run of the default branch's HEAD commit failed |
| `immutable` | release immutability is disabled (skipped silently when the token can't read the setting) |
| `tests` | a PHP repo (`composer.json` at the root of the default branch) has no `tests/` folder or no workflow whose file name contains `test` |
| `migrations` | a `database/migrations/*.php.stub` file isn't registered via `hasMigration()`/`hasMigrations()` in `src/*ServiceProvider.php` (its name never appears as a string there) (skipped when the provider uses `discoversMigrations()`) |
| `pinned` | `composer.json` on the default branch requires a package at an exact version (`"1.0"`, `"2.1.3"`) instead of a range: usually a lost `^` (`composer.bat` on Windows strips `^` and `~`) |
| `compat` | Multi-branch packages: the README compatibility table must have a row per `N.x` branch naming the Filament major that branch's `composer.json` requires, and no row for a branch that doesn't exist |
| `kit-drift` | Starter kits (`*kit`, `*kitvN`, `*themevN` with FilaKit's `install.php`): the shared infra and framework files (workflows, `install.php`, `phpunit.xml`, `config/cache.php`…) must be identical to the FilaKit base of that version (`filakit`, `filakitv4`, `filakitv5`). One tree call per kit |
| `stale-own` | Starter kits: `composer.lock` locks one of the owner's packages below its newest stable release of the same major (`composer update vendor/*` would bring it). Reads the lock plus one Packagist call per package, cached for the run |
| `own-major` | `composer.json` (on every `N.x` branch, else the default branch) requires one of the owner's Filament-agnostic packages (`vendor/*`, except `vendor/filament-*`, which follow the branch's Filament major) with a constraint that does not allow its newest released major. One Packagist call per package, cached for the run |
| `changelog` | `.github/workflows/update-changelog.yml` (on the default branch and on every `N.x` branch) uses `stefanzweifel/changelog-updater-action` at a commit other than `--changelog-updater-sha`, or at a floating tag/branch (`@v1`, `@main`) (skipped without it). One call per branch |
| `assets` | the default branch commits `public/vendor/livewire` but has no `.github/workflows/assets.yml`, so nothing notices when Dependabot bumps `composer.lock` and leaves the published assets on the previous release. One tree call per repo, shared with `kit-drift` and `stale-own` |
| `dependabot-ignore` | Multi-branch packages: each `N.x` composer entry in `dependabot.yml` must ignore the next major of the branch's Filament package (`>=4.0` on a Filament 3 branch), or Dependabot opens cross-major PRs |
| `dependabot-prs` | an open Dependabot pull request has failing checks |
| `social` | a public repo still uses GitHub's generated social preview image (one GraphQL call per 100 repos) |
| `catalog` | an entry of `--catalog` (a `plugins.json`) has no GitHub repo, an archived one, or no Packagist package; or the owner publishes a Packagist package the catalog doesn't list and whose repo isn't archived (skipped without it) |

```bash
repos audit acme --only=ci,dependabot-prs   # just the red builds
repos audit acme --only=catalog --catalog=plugins.json --catalog-ignore=acme/website
repos audit acme --only=changelog --changelog-updater-sha=f7c43fed0c8760b25199be6eae5c28fc22830ec6 # v1.13.3
repos audit acme --skip=clone --filter=filament
repos audit acme --exclude=legacy-app,old-site # leave known exceptions out
repos audit acme --json > audit.json        # pure JSON, no progress bar
```

The catalog is a JSON object of categories; every nested object with a `title` and a `package` (`vendor/name`) is an entry, and an optional `repo` gives the GitHub path when it differs from `package`. Entries under `startkit`, `filament`, `laravel`, `laravelZero`, `cli` and `cakephp` must be on Packagist.

Network errors and GitHub 5xx are retried; a repo that still can't be read is reported as an `error` finding and the audit moves on. Archived repos and forks are skipped unless you pass `--include-archived` / `--include-forks`. The command exits `1` when it finds anything, so it can gate a CI job.

### Supported hosts

| Host | Auth | Notes |
|------|------|-------|
| GitHub | Personal access token, or `--device` flow | Bulk clone/issues via `orgs/{org}/repos` or `users/{user}/repos`; issues search via `search/issues`. |
| GitLab | Personal access token, or `--device` flow | Bulk clone/issues via `groups/{ns}/projects` or `users/{ns}/projects`. |
| Bitbucket | Account email + API token | Same auth shape as `bb-cli`. Issues skipped for repos with no issue tracker enabled. No device flow — Bitbucket doesn't support it. |

## Development

```bash
composer install
composer test       # Pest tests + Pint lint
composer lint        # Auto-fix style
composer phpstan      # Static analysis
composer build        # Build the PHAR into builds/repos
```

## License

MIT © Jefferson Goncalves
