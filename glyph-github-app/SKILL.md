---
name: glyph-github-app
description: "Install the Glyph GitHub App (glyph-bot) on the user's repo so Glyph can open PRs that fix bugs detected from telemetry. Covers permissions, install URL, repo-to-service mapping, verification, and uninstall. Invoked from glyph-onboard Step 4 or directly via 'install Glyph GitHub App', 'give Glyph repo access', 'let Glyph open PRs'."
---

# Glyph GitHub App install

The `glyph-bot` GitHub App is what makes Glyph different from a logs/metrics dashboard. Telemetry tells Glyph **what** broke; the GitHub App lets Glyph **fix it** by opening a pull request against the repo where the broken service lives.

This skill is invoked from `glyph-onboard` Step 4 after OTel install. It can also run standalone if the user has telemetry flowing but skipped the GitHub App step.

## What the app does

- **Reads code** at incident time to understand the failing path. RAG over the repo's source.
- **Opens pull requests** with proposed fixes. Always via PR — Glyph never pushes to `main` directly.
- **Posts review comments** explaining why it picked the diff (which spans implicated which lines).
- **Reads issues** to correlate incidents with existing reports.
- **Does not** read your `.env`, secrets, or anything under `.gitignore` — the App only sees committed source.
- **Does not** install webhooks. Glyph triggers PR generation from incident pipelines, not from GitHub push events.

## Required permissions

When the install screen appears, the App requests:

| Scope | Access | Why |
|---|---|---|
| Contents | Read + Write | Read source for RAG, write branches for PRs |
| Pull requests | Write | Open PRs and post review comments |
| Issues | Read | Correlate incidents with open issues |
| Metadata | Read | Always required by GitHub |
| Members | (none) | Not requested |
| Organization permissions | (none) | Not requested |

If the user is installing on an org account, they may see "Approval required" if the org restricts third-party apps. Tell them to ask the org admin to approve `glyph-bot`. Glyph cannot proceed without it.

## Install flow

1. Open the install URL in the user's browser:

   ```
   https://github.com/apps/glyph-bot/installations/new
   ```

   Use the platform's open-browser hook if available; otherwise print the URL and ask the user to open it.

2. On the install screen, GitHub asks "Install on" — personal account or org. The user picks.

3. "Repository access" — choose between **All repositories** and **Only select repositories**. Recommend **Only select repositories** and pick **one** repo to start: the one whose `vcs.repository.url.full` attribute you just set in OTel bootstrap. Starting narrow earns trust; the user can add more from `https://app.glyph.dev/repos` later.

4. After clicking Install, GitHub redirects to `https://app.glyph.dev/auth/github/callback`. Glyph receives the installation ID and stores it against the user's Glyph account.

## Repo-to-service mapping

This is the most common onboarding failure. Surface it explicitly.

Glyph maps **incidents → repos** via the `vcs.repository.url.full` resource attribute on the failing service's spans. If that attribute doesn't match the canonical URL of a repo the GitHub App is installed on, Glyph receives the telemetry but can't open a PR.

Walk the user through this verification:

1. Open `https://app.glyph.dev/services` — confirm each service has a value for `vcs.repository.url.full` in its details.
2. Open `https://app.glyph.dev/repos` — confirm the same URLs appear in the installed-repos list.
3. If a service's URL doesn't appear in the installed repos, either re-run the GitHub App install and add the repo, **or** fix the `vcs.repository.url.full` value in that service's bootstrap (typo, wrong owner, or `git@github.com:...` SSH URL instead of HTTPS).

The canonical URL form is `https://github.com/<owner>/<repo>` — no trailing slash, no `.git` suffix.

## Verifying install

After redirect:

1. Agent fetches `https://app.glyph.dev/api/installations` with the user's Glyph session cookie.
2. Response shape:

   ```json
   {
     "installations": [
       {
         "installationId": 12345,
         "account": "acme",
         "repos": ["acme/api", "acme/web"],
         "createdAt": "2026-05-12T10:00:00Z"
       }
     ]
   }
   ```

3. Confirm the repo the user just installed appears. If the list is empty or missing the repo, the GitHub redirect was interrupted — tell the user to re-run the install URL.

If the agent can't make authenticated requests to `app.glyph.dev` (e.g., running in a headless CI environment), fall back to telling the user "Open https://app.glyph.dev/repos and confirm <owner>/<repo> appears."

## Common issues

- **Org-restricted apps.** Org admin must approve `glyph-bot` before any member can install it. GitHub shows a "Request" button instead of "Install" — the user clicks it and the admin gets an email.
- **Wrong account.** User installed on their personal account but the repo lives in an org (or vice versa). Re-install on the correct account.
- **SSH URL in `vcs.repository.url.full`.** `git@github.com:acme/api.git` won't match `https://github.com/acme/api`. Always use the HTTPS form.
- **Repo renamed after install.** GitHub redirects old URLs internally, but Glyph caches the URL it received. Re-run install if the user renamed the repo.
- **Private fork installed instead of upstream.** Glyph will open PRs on whichever repo is installed. If the user wants PRs on the upstream, they install on the upstream.

## Removal

The user can uninstall at any time from `https://github.com/settings/installations` (personal) or `https://github.com/organizations/<org>/settings/installations` (org).

After uninstall:
- Glyph stops being able to open new PRs immediately (the GitHub API rejects the now-invalid installation token).
- Existing open PRs from Glyph remain — they're regular PRs and the user can merge or close them as normal.
- Glyph deletes the cached installation record within 24h.
- **Telemetry continues to flow** — the OTel side is unaffected by GitHub App removal. The user can keep using Glyph as a passive observability backend without the PR-write side.

This separation is intentional. The PR-write side is opt-in and reversible without touching telemetry.

## Anti-patterns

- Don't request more scopes than this skill lists. Anything beyond Contents / PRs / Issues / Metadata is over-reach.
- Don't ask the user to paste a personal access token. The GitHub App flow is the only supported install.
- Don't auto-open PRs against `main` immediately after install. The first incident → PR loop happens organically when traces show an actual failure. Premature PRs erode trust.
- Don't store the installation token client-side. Glyph backend holds it, scoped to the user's Glyph project.
