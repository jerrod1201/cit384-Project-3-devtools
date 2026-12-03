# CIT-384 Project 3: Chrome DevTools
Live Site: https://jerrod1201.github.io/cit384-Project-3-devtools/

This Project 2 copy is Maximus's Giga Pet. Its DevTools examples use the JavaScript arrays, objects, variables, and functions already used by the project.

## Run the project

Serve this folder over HTTP, then open `http://localhost:PORT/` in Chrome and open DevTools with **F12**. The project includes examples of `console.info()`, `console.log()`, `console.warn()`, `console.error()`, `console.table()`, `console.group()` / `console.groupEnd()`, and `%c` styling.

Open **DevTools practice triggers** to generate a missing-image network error, an uncaught `TypeError`, or a long-handler violation.

## Debugging exercise

1. Temporarily change the weight update in `clickedPlayButton()` from `-= 1` to `+= 1`, reload, and click **Play** to reproduce the incorrect increase.
2. In **Sources**, open `script.js` and set a line breakpoint on the weight update.
3. Click **Play** to pause. Inspect `pet_info` in **Scope**, add `pet_info.weight` to **Watch**, and evaluate `pet_info.weight` in the Console drawer.
4. Fix the line to `-= 1`, save the source, then click **Play** again to verify the weight decreases. The checked-in code contains the fix.

## Submission

Save the labeled DevTools screenshots and the assignment PDF in `assets/`.
