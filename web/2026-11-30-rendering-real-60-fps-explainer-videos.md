<sub><a href="../README.md">Back to the notebook</a></sub>

# Rendering explainer videos at a real 60 fps, and checking the files instead of trusting them

<a href="./"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/tag-web-dark.svg"><img src="../assets/tag-web.svg" alt="Web" height="22"></picture></a>&nbsp; **Date:** 2026-11-30

## What I built or changed

- Redid the two short videos on a company website's home page: a "before" video of a student struggling with paper T-accounts, and an "after" video of the same exercise in the company's simulator.
- Both videos are animations written in HTML, SVG and canvas. A small Node script opens the page in a headless browser, sets the animation to each frame's exact time, takes a screenshot and pipes it into ffmpeg, one frame every 1/60 of a second.
- Rebuilt the "after" video's timing inside the animation instead of slowing the video file down, and made a second, taller version for phones.
- Went through several rounds of feedback on both videos with the person who owns the site, changing only what was asked each time.

## What I learned

- Why the old video stuttered: it had been slowed down by stretching a 30 fps file (every frame shown twice) and then letting ffmpeg invent the missing frames (`minterpolate`), which warps moving parts. Smooth motion comes from rendering every frame at its own time, not from fixing the file afterwards.
- A video can say "60 fps" in its metadata and still be choppy. The real check is the frame count: `ffprobe` must show `60/1` and a number of frames equal to the duration times 60, with every frame 1/60 s apart.
- Looping videos need a seamless join. I compared the first and last frames (PSNR/SSIM) to make sure the restart doesn't jump.
- Annotations look sloppy when their sizes are guessed. Measuring the real text box in the browser and sizing the red circles from it, plus an automatic check that no circle leaves the frame, fixed circles that missed their text.
- When someone loves the old version, rebuilding from scratch is the wrong move. Starting from the approved version and changing only the requested parts got a "yes" much faster than my first full redesign.
- Looking at low-resolution contact sheets of many frames is a cheap way to review a long video before watching it.

## Tools used

- HTML, SVG, Canvas, JavaScript
- Playwright (headless Chromium) to render frames
- ffmpeg and ffprobe (H.264, constant 60 fps, PSNR/SSIM checks)
- A motion-graphics toolkit for the "after" video
- Claude Code, with helper agents working on each video in parallel

## Link to the project repo

- Private work project, not linked.
