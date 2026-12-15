<sub><a href="../README.md">Back to the notebook</a></sub>

# Getting pull requests merged in a real open source project

<a href="./"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/tag-python-dark.svg"><img src="../assets/tag-python.svg" alt="Python" height="22"></picture></a>&nbsp; **Date:** 2026-12-15

## What I built or changed

- Picked `odxtools`, an open source Python library and command-line tool for automotive diagnostic files, because its maintainers merge outside contributions quickly.
- Instead of reading issue lists, I ran the tool on the example file that ships with the project, using its commands and flags. Two real bugs turned up, and both fixes were merged:
  - The loader accepted an `index.xml` from any folder inside a diagnostic archive, when only the one in the root is the catalog.
  - The `decode` command turned input like `0x3E 0x00` into the wrong bytes without any warning, and crashed on `0x0102`.
- Wrote the fixes with tests, and ran the whole test suite plus the project's formatters and type checker before opening each pull request.
- Answered review comments and changed the second pull request twice after feedback.

## What I learned

- Running the real tool on the project's own examples finds bugs that reading the code does not.
- Read the contribution rules before the first commit. This project needs every commit signed off (`git commit -s`) and runs `ruff`, `yapf` and `mypy`.
- A missing sign-off blocks the merge even when the code is accepted. My last commit did not have one, so I fixed it with `git commit --amend -s` and `git push --force-with-lease`. The maintainer merged it the same morning.
- Be honest in review replies. When a reviewer asked for the line in the standard that backs my change, I said I could not quote it, because the standard is paid, and showed what I had checked in the example files.
- Reuse what the project already has. The `decode` fix went through the library's existing hex parser, so bad input raises a clear error.
- Small and checked beats big. Each pull request changes one behaviour and says what I ran, what happened before and after, and nothing more.

## Tools used

- Python, pytest, ruff, yapf, mypy
- The `odxtools` command-line tool and its example diagnostic file
- Git (sign-off, amend, force-with-lease) and the GitHub CLI

## Link to the project repo

- [odxtools](https://github.com/mercedes-benz/odxtools)
- [Pull request: only a root-level index.xml is the catalog](https://github.com/mercedes-benz/odxtools/pull/551)
- [Pull request: decode ignores the 0x in values like 0x3E 0x00](https://github.com/mercedes-benz/odxtools/pull/556)
