<sub><a href="../README.md">Back to the notebook</a></sub>

# Finding real bugs by running a project's documentation examples

<a href="./"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/tag-web-dark.svg"><img src="../assets/tag-web.svg" alt="Web" height="22"></picture></a>&nbsp; **Date:** 2026-12-14

## What I built or changed

- Wanted to contribute to open source, but the beginner issues in popular projects were all taken or already had a pull request. So I tried something else: running the code examples in the Cloudflare documentation.
- Ran the Workers, Turnstile, KV, R2, D1 and Durable Objects examples in a local Workers runtime. Most worked. Three real problems turned up:
  - a Turnstile example that called `.json` without the parentheses, so every valid token was rejected
  - a KV caching example with a time-to-live below the minimum KV allows, and two regular expressions with a stray backslash that never matched
  - the JavaScript version of the same Turnstile example, which failed four ways: invalid syntax, the request body read twice, `self.env` instead of `env`, and the origin fetched before the POST check
- Opened two pull requests with the fixes (one for each page). They are still waiting for review.
- Also ran the examples from another project's documentation (Hugging Face's `huggingface_hub`). Nothing there was worth a pull request.

## What I learned

- Running an example finds what reading it doesn't. Each bug looked fine on the page and only showed up when I sent a real request.
- A failing example is not always a bug. Many failures were a missing login, a rate limit, or a snippet that continues from the one above it. Sorting those out takes more time than finding the real ones.
- Read what the maintainers said before you send a fix. A closed issue showed that Cloudflare leaves some response fields out of the docs on purpose, so my first docs change would have been turned down. I dropped it.
- A test setup can stand in for the real thing. A tiny local server worked as the website behind the Worker, and the provider's test keys let me check a Turnstile flow without a real account.
- Check that nobody else is on it first: open and closed issues, pull requests and the file's history.
- A fix belongs with its proof. Each pull request says what I ran, what happened before and after, and nothing more.

## Tools used

- Cloudflare Workers, Turnstile, KV, R2, D1 and Durable Objects (the local runtime that Wrangler starts)
- Node.js, the TypeScript compiler, curl
- Git, GitHub CLI and pull requests

## Link to the project repo

- [Pull request: fix the Turnstile HTMLRewriter example](https://github.com/cloudflare/cloudflare-docs/pull/36393)
- [Pull request: fix the KV cache example](https://github.com/cloudflare/cloudflare-docs/pull/36394)
