# Sofa Summit: project notes for Claude

Read this first. It is the memory of the earlier work on this project, so edits can continue from here.

## What this is

Sofa Summit is the project and repository name. It is a one-hour New Year evening for a couple, made as a single web page and reused every year. First made in December 2026 for 2027. They sit together, go through ten conversation cards on the TV, play quick games in between, and finish with a Pinterest-style vision board to print. It is loosely inspired by Gretchen Rubin's general ideas (a word for the year, a list such as "27 for 2027", small concrete habits). The content is original. Her "Design Your Year" page could not be opened while making this, so do not claim it follows that page.

**How it is used:** open the GitHub Pages link on a laptop, connect to the TV by HDMI, and type answers on the laptop. No install, no login, no server.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: styles, cards, games, vision board, AI prompts and the stand-in pictures (embedded, so the file is large) |
| `make-pictures.html` | Source of the 12 stand-in pictures, drawn with WebGL. Not needed to run the site |
| `README.md` | Setup and how-to for the couple. Update it when something they do changes |
| `CLAUDE.md` | These notes |

`index.html` has very long lines holding the pictures (`const photos=[...]`). Search for what you need and read small parts, rather than reading the whole file.

## What the couple asked for

- An activity for two, in the evening, about one hour, mixing screen and paper.
- Warm and cozy, fun and interactive.
- A final board that looks **realistic and like Pinterest**: overlapping photos, quote cards, a big year in the middle. An earlier worksheet-style board was rejected as "too bookish", and cartoon drawings were rejected as not realistic. Do not go back to either.
- Topics that matter most: the two of them, moving into a place of their own, both growing in their careers (in the same or a better company), health, travel.
- Quick games of 5 to 10 seconds between cards, and tic-tac-toe.
- Easy to open at home on any laptop.
- Not tied to one year: the same page is used every year, with small changes.

## How the page works

**The year** is worked out in one place, near the top of the main script. `Y` is the year the evening is for (next year from October, otherwise this year), `NN` is the list length (27 for 2027), and `K` starts the names of the saved data. `?year=2030` in the link overrides it. Never type a year into the text: use `Y`, `Y-1` and `NN`.

**Cards.** The `cards` array near the top of the main script. `t` title, `m` minutes, `l` intro, `q` questions, `x` spare questions for "Swap", `f` answers to type as `[key, label, example]`. Minutes add up to 60; keep it that way when changing cards.

Order: Settle in 3, Look back at 2026 6, Us as a couple 7, A place of our own 10, Careers we are proud of 10, Health and joy 6, Travel and adventure 6, Our word for the year 4, the yearly list 5, First small steps 3.

**People** are called "left seat" and "right seat", so no names are needed.

**Games.** `GAMES` holds names and hints, `play` holds the logic, and `breaks` says which game pops up after which card (counting from 0). Left seat uses A, right seat uses L; Mind match also uses S and K. Scores add up during the evening and reset on refresh. The winner picks the next date night.

**Vision board.** `spots` places the 12 pictures and `quotes` places the text cards, in hundredths of the board's width (the board is 141.4 high, A4 portrait). Quote cards fill in from the typed answers and can be edited on the board. Pictures change only when someone adds them. `labels`, `photos` and the picture list in `prompts()` must stay in the same order as `spots`.

**AI prompts.** `prompts()` writes two prompts from the answers: the whole board in one image, or twelve separate pictures. They ask for real-looking photos, no recognizable faces and no logos.

**Looks.** Golden neutrals, Creative desk and Soft blush: colors in the CSS (`.desk`, `.blush`), wording for the AI in `looks`.

**Printing.** The Print button gives two A4 portrait pages: the board, then the list. "Print list only" gives one page, for printing before the evening. Row height adjusts to the list length. The rules are in `@media print`.

**Saved data.** Only in the visitor's own browser: for 2027 the names are `eve27v2` (answers, edited words, look, current card), `eve27p` (added pictures) and `eve27w` (one finished image); the number follows the year, so each year starts blank. Keep this pattern, or saved answers will be lost.

## Rules for changes

- Keep everything in one `index.html` that works on GitHub Pages without a build step.
- The repository is public. Never put names, employers, addresses, money details or real answers in any file.
- Text must be readable on a TV from a sofa. Check at 1366 x 768 and 1920 x 1080, and on a phone.
- The evening screens use deep wine, peach and marigold with a handwritten title font (Caveat). The board uses its own look (Montserrat and Playfair Display).
- Plain, warm wording. No emoji.
- After a change, check: all cards move forward and back, a break game leads on to the next card, typed answers reach the board and prompts, added pictures appear, and printing still gives two pages.

## Not tested yet

- Showing it on a real TV.
- Printing on real paper.
- The AI prompts in ChatGPT or Gemini.

## Ideas for later

- Put the couple's own AI-made pictures in as the default pictures (only if they are happy for them to be public).
- Each December, ask the couple what changed since last year (did they move, change jobs, pick new goals?) and refresh the cards, picture subjects and default quote words to match. "A place of our own" is the first one to revisit.
- A short check-in version for spring, summer and autumn.
