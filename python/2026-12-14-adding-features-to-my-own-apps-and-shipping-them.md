<sub><a href="../README.md">Back to the notebook</a></sub>

# Adding features to my own apps, proving them with tests, and shipping a release

<a href="./"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/tag-python-dark.svg"><img src="../assets/tag-python.svg" alt="Python" height="22"></picture></a>&nbsp; **Date:** 2026-12-14

## What I built or changed

- Went through two of my own apps, the reselling tracker and the spreadsheet cleaner, looking for what would make them easier to use, and for code that could be shorter.
- Added to the reselling tracker:
  - a "lowest offer to accept" box that shows the lowest buyer offer that still keeps a profit or margin I choose
  - a button that downloads every sale as a CSV file for a spreadsheet
- Added to the spreadsheet cleaner: running a saved transform on several files in one command, and a one-line summary after each run of how many rows and which columns changed.
- Merged the pull requests once their checks passed, built the new Windows download, tried it on a throwaway data folder, and published it as v0.3.0.
- The check for shorter code found only small repeats whose fix cost as many lines as it saved, so I left them alone.

## What I learned

- A good feature starts from the question a user asks. "What is the lowest offer I should take?" is the profit calculation run backwards, so I searched for the price instead of building a second formula.
- Test a clever shortcut against the slow, obvious answer. The lowest-offer search is checked against trying every price one cent at a time, over many combinations of cost, fee and shipping. Rounding to the cent needed a small extra check next to the result.
- A spreadsheet runs a cell that starts with `=` as a formula, and Excel needs a marker at the start of a file to show the euro sign. Both are small things you only hear about once you export a real file.
- A packaged app can break in a way the tests miss. My new module wasn't in the list the launcher uses to bundle code, so the download would have failed to start. Only the built file proves it works.
- Two pull requests that change the same lines will conflict. Merge the main branch into the second one, keep both changes, run the tests again, then merge.
- Test the release on a copy of the data, and watch the port. The app always uses the same one, so a test copy that is still running can make a real launch join it and then lose its server.
- Not every tidy-up is worth a pull request. If it doesn't make the code shorter or the app better, it's only change.

## Tools used

- Python, Streamlit, SQLite, pytest, Typer, ruff
- PyInstaller for the Windows download
- Git, GitHub CLI, pull requests and releases

## Link to the project repo

- [igoresik/reseller-tracker](https://github.com/igoresik/reseller-tracker)
- [igoresik/schema-engine](https://github.com/igoresik/schema-engine)
