# Avengers: Doomsday Eligibility Exam

A fan-made standardized test, styled after the SAT, that decides whether you are ready to see *Avengers: Doomsday*.

**Take the test:** https://doomsdayeligibilityexam.vercel.app

## What it is

The SMAT (Standardized Multiversal Aptitude Test) is a timed, two-section exam on the Marvel Cinematic Universe and the Fox X-Men films. Every version of the test covers all 15 titles on the official Countdown to Avengers: Doomsday watchlist from Disney+, and every candidate gets a different form.

| Part | Questions | Time |
|---|---|---|
| Section 1: MCU Continuity | 22 | 26 minutes |
| Scheduled break | | 10 minutes |
| Section 2: Mutants and the Multiverse | 22 | 26 minutes |

## Scoring

Each section is scored from 200 to 800 in 10-point steps, for a total from 400 to 1600. There is no penalty for guessing.

| Total score | Result |
|---|---|
| 1400 to 1600 | Eligible with distinction |
| 1200 to 1390 | Eligible |
| 1000 to 1190 | Conditionally eligible, remedial viewing required |
| 400 to 990 | Not eligible |

The percentile on the score report compares your total with a simulated population (mean 1050) and is for entertainment only.

## Features

| Feature | Details |
|---|---|
| Randomized forms | 132 questions in total. Each of the 44 question spots has 3 versions about the same title, and one is picked at random every time the test opens. |
| Shuffling | Question order and A to D answer order change for every candidate, so answer letters can't be shared. |
| Registration number | A new random number is generated for every attempt. |
| Required name | The test won't start without a valid name. |
| Timer | Each section auto-submits when time runs out. The timer can be hidden. |
| Review tools | Mark questions for review, jump between questions, and check your work before submitting. |
| Score report | Section scores, total, percentile, verdict, and a full answer review with explanations. |
| Watchlist checklist | Each of the 15 official watchlist titles is marked Cleared or Rewatch based on your answers. |
| Result card | A one-screen summary that's easy to screenshot. |
| PDF download | Saves your score report as a one-page PDF. |

## Official watchlist covered

1. X-Men (2000)
2. X2: X-Men United (2003)
3. Captain America: The First Avenger (2011)
4. The Avengers (2012)
5. Avengers: Infinity War (2018)
6. Avengers: Endgame (2019)
7. Loki (2021), Disney+ series
8. Shang-Chi and the Legend of the Ten Rings (2021)
9. Spider-Man: No Way Home (2021)
10. Doctor Strange in the Multiverse of Madness (2022)
11. Black Panther: Wakanda Forever (2022)
12. Deadpool & Wolverine (2024)
13. Captain America: Brave New World (2025)
14. Thunderbolts* (2025)
15. The Fantastic Four: First Steps (2025)

Source: [Countdown to Avengers: Doomsday on Disney+](https://www.disneyplus.com/explore/articles/countdown-to-avengers-doomsday)

## How it's built

The whole site is a single `index.html` file with plain HTML, CSS, and JavaScript. There is no build step and no framework.

| Dependency | Used for |
|---|---|
| [jsPDF 2.5.1](https://cdnjs.com/libraries/jspdf) | Generating the PDF score report |
| Google Fonts (Libre Franklin, Source Serif 4) | Typography |

## Deploying

The site is hosted on Vercel and deploys automatically from this repository.

1. Push or upload a new `index.html` to the main branch.
2. Vercel redeploys in a few seconds.
3. The live link stays the same.

To run it locally, just open `index.html` in any browser.

## Adding or editing questions

Questions live in two arrays in the script: `B1` for Section 1 and `B2` for Section 2. Each entry is one question spot holding 3 versions about the same title, and each version looks like this:

`q(FILM, "Passage text", "Question", ["Choice 1", "Choice 2", "Choice 3", "Choice 4"], CORRECT_INDEX, "Explanation")`

`CORRECT_INDEX` counts from 0, so 0 means the first choice in the list. Choices are shuffled when the test runs, so the order you write them in doesn't matter. Keep exactly 4 choices and 3 versions per spot so every form stays balanced.

## Disclaimer

This is an unofficial fan-made test made for fun. It is not affiliated with or endorsed by Marvel Studios, Disney, or the College Board. All character and film names belong to their respective owners.
