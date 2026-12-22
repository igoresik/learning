<sub><a href="../README.md">Back to the notebook</a></sub>

# Contributing to more open source projects: docs fixes, a guard test and a private security report

<a href="./"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/tag-python-dark.svg"><img src="../assets/tag-python.svg" alt="Python" height="22"></picture></a>&nbsp; **Date:** 2026-12-22

## What I built or changed

- Went from one project to four, and got fixes merged in three of them:
  - **Cloudflare docs:** two broken code examples, found by running them with `wrangler dev` instead of only reading them. One Turnstile example never validated a token, and one Workers KV example failed on its first request.
  - **Scout** (a Python command-line tool): the same kind of small command-line fixes as before, such as listing the valid names when a command gets an unknown one, and commands with no description in `--help`. Four pull requests merged.
  - **odex.viewer** (Mercedes-Benz): a path traversal in the web server, reported privately first. The maintainer asked for a public pull request, and it was merged.
- Opened three more pull requests that are waiting for review:
  - Another unknown-name message for the Scout `schedule show` command.
  - A test that walks the whole Scout command tree and fails if any visible command or option has no help text. It needs no allowlist because other contributors had already fixed every gap.
  - A fix so the odex.viewer Docker image serves its web UI.

## What I learned

- A finding is only worth a pull request after I reproduce it and check that nobody else has covered it. Before each one I searched the issues and pull requests, and I read why maintainers had closed similar ones.
- For a security problem, write to the maintainers privately first with the steps to reproduce, the impact and a tested fix, and open a public pull request only when they say so.
- Read the repo's own rules. Scout wants a changelog fragment file for every change and a comment on the issue before you start. odxtools needs a signed-off commit.
- One test over the whole command tree protects a project better than fixing gaps one by one.
- Say exactly what I tested. For the Docker fix I only simulated the image layout, so the pull request says I did not build the real image.
- Plain checks catch real bugs: run the examples, run the tool with odd input, run the tests before and after.

## Tools used

- Python, pytest, Typer, Flask
- Wrangler and Cloudflare Workers (to run documentation examples locally)
- Git (sign-off, branches, forks) and the GitHub CLI

## Link to the project repo

- [Cloudflare docs: Turnstile example fix (merged)](https://github.com/cloudflare/cloudflare-docs/pull/36393)
- [Cloudflare docs: KV cache example fix (merged)](https://github.com/cloudflare/cloudflare-docs/pull/36394)
- [odex.viewer: refuse paths outside the frontend folder (merged)](https://github.com/mercedes-benz/odex.viewer/pull/69)
- [odex.viewer: Docker image serves the UI (open)](https://github.com/mercedes-benz/odex.viewer/pull/70)
- [Scout: schedule show lists slots (merged)](https://github.com/Raven-Scout/Scout/pull/1139)
- [Scout: test that every command has help text (open)](https://github.com/Raven-Scout/Scout/pull/1187)
