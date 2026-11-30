<sub><a href="../README.md">Back to the notebook</a></sub>

# Serving a different video to phones and desktops, and checking what production really serves

<a href="./"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/tag-web-dark.svg"><img src="../assets/tag-web.svg" alt="Web" height="22"></picture></a>&nbsp; **Date:** 2026-11-30

## What I built or changed

- Made a home-page section wider so a 16:9 video could show the simulator with its two financial statements beside it on desktop, and added a tall version of the video for phones with the statements underneath.
- Simplified the phone version of the landing page: removed a heavy interactive section, added a second "How it works" button and a short note next to the hero graphic, in all four site languages.
- Fixed small accessibility issues found with Lighthouse and axe: a button whose visible text wasn't part of its accessible name, and headings that skipped a level.
- Shipped each change as its own pull request and checked the result on the live site.

## What I learned

- Two videos can share one spot without doubling the download: each one only loads when it gets near the screen, and the one hidden with CSS on that screen size never gets near it, so a phone only downloads the phone version.
- Text inside a video has to be designed for the size it's shown at. A video shown at about a third of its width needs much bigger text than looks right in the editor.
- The accessible name of a button should contain its visible text. Using a visually hidden prefix instead of an `aria-label` that replaced the text fixed the Lighthouse warning.
- A merged pull request isn't the same as a live change. The hosting platform never deployed one merge, and redeploying the latest production build only rebuilt the previous commit. I found it by listing the deployments through the GitHub API and comparing commits, then deployed the right commit and confirmed the new text was live.
- Checking the live site directly (file sizes, page text, a phone-sized screenshot) is the only proof that a change is really out.

## Tools used

- Next.js, React, Tailwind CSS, next-intl
- Playwright for desktop and phone screenshots
- Lighthouse and axe-core for accessibility checks
- GitHub CLI and API, Vercel

## Link to the project repo

- Private work project, not linked.
