# GCSE Maths Tutor

An interactive maths tutor for **Years 7 to 10**, from Key Stage 3 into GCSE. It teaches with a **ladder of hints**: when you get stuck you can ask for up to three hints, each a bit more helpful than the last, and the full worked solution only appears at the very top.

**Try it online:** https://maadhavac.github.io/GCSE-Maths-Tutor/

## How to use it

**Online:** open the link above. Nothing to install.

**On your own computer:** download or clone this repository and double-click `index.html`. It opens in your web browser.

## Install it as an app

GCSE Maths Tutor is a Progressive Web App (PWA). Once it's on a website you can install it like an app: it gets its own icon, opens full screen without the browser bars, and works offline.

- **Android phone (Chrome):** open the link, then tap **Install app** on the page (or ⋮ → **Install app**).
- **iPhone or iPad (Safari):** open the link, tap **Share**, then **Add to Home Screen**.
- **Computer (Chrome or Edge):** click **Install app** on the page, or the install icon in the address bar.

Opening `index.html` straight from your computer still works, but you can only install it and use it offline when it comes from a website (`https://`), because browsers only allow offline mode on websites.

## What's in the app

| Page | What it does |
|---|---|
| **Home** | A welcome page with your totals and a card for each area of maths. |
| **Practise** | Pick a topic and a level. Try the question on your own, then climb the hint ladder if you need to. |
| **Quiz** | 8 questions with **no hints**, on one topic, a whole area or everything mixed. Take one before and one after practising to see how much you've improved. |
| **My progress** | Your results for each topic, your quiz scores, a before and after comparison, and a button to copy everything into a spreadsheet. |

The **Topics** button opens a menu of every topic, grouped by area, with a year filter and a search box. The **Background** button lets you pick a ready-made background or make your own (colours, a pattern, or your own photo) and save it.

## Features

- **41 topics** across five areas, with a Year 7 / 8 / 9 / 10 filter.
- **Hint ladder:** three hints that get gradually more helpful, then the worked solution.
- **Mistake spotting:** recognises common errors (sign slips, squaring a negative, using the diameter instead of the radius, forgetting to flip an inequality, mixing up with and without replacement) and says what went wrong.
- **"Almost" answers:** if your answer is right but in the wrong form (a fraction that isn't simplified, a bracket left in, a number not rounded, a surd that can be simplified), it tells you that instead of just marking it wrong.
- **Lots of answer types:** numbers, expressions, fractions, ratios, inequalities, pairs of answers (`x = 3, y = 2`), two solutions of a quadratic, surds like `3√2`, coordinates like `(1, −4)`, standard form, prime factors, and exact answers with π.
- **Diagrams** for circle theorems and quadratic graphs, drawn to scale from each question's own numbers.
- **Endless questions:** every question is made up randomly, so you never run out.
- **Foundation, Higher and Auto levels.** Auto moves you up after 3 correct answers in a row (with 1 hint or fewer) and back down after 2 worked solutions shown in a row.
- **Works offline and can be installed** once it's on a website.
- **Light and dark mode**, and it works on phones, tablets and computers.
- **Your progress and background are saved in your own browser.** Nothing is sent anywhere.

## Topics

**Number (12):** Negative numbers (Y7) · Order of operations (Y7) · Rounding (Y7–8) · HCF and LCM (Y7) · Prime factors (Y8) · Fractions (Y7–8) · Fractions, decimals, percentages (Y7) · Percentages (Y7–9) · Powers and roots (Y7–8) · Standard form (Y9–10) · Negative and fractional indices (Y10) · Surds (Y10)

**Algebra (13):** Simplifying expressions (Y7) · Substitution (Y7) · Linear equations (Y7–8) · Expanding brackets (Y8) · Factorising (Y8–9) · Sequences (Y7–8) · Inequalities (Y8–9) · Index laws (Y8–9) · Rearranging formulae (Y9) · Straight-line graphs (Y8–9) · Simultaneous equations (Y9–10) · Quadratic equations (Y10) · Quadratic graphs (Y10)

**Ratio & proportion (5):** Simplifying ratios (Y7) · Sharing in a ratio (Y7–8) · Proportion (Y8–9) · Speed, distance, time (Y8–9) · Compound interest and reverse percentages (Y10)

**Geometry & measures (8):** Angle facts (Y7–8) · Angles in polygons (Y8) · Area and perimeter (Y7–8) · Circles (Y8–9) · Volume (Y8–9) · Pythagoras' theorem (Y9–10) · Trigonometry, SOH CAH TOA (Y10) · Circle theorems (Y10)

**Probability & statistics (3):** Probability (Y7–9) · Averages and range (Y7–8) · Combined events (Y10)

## Does it actually work?

The quiz is there to find out. Take a quiz on a topic **before** you practise it, practise it with the hints, then take the same quiz again **after**. The **My progress** page puts the two scores side by side. A third quiz a week later shows whether it stuck.

## What's in this folder

```
index.html        the app (pages, styles and the code that runs it)
maths.js          the maths engine: reads and checks answers, spots mistakes, draws diagrams
topics/           the questions, hints and worked solutions, one file per area
  number.js  algebra.js  ratio.js  geometry.js  stats.js
sw.js             the service worker that makes it work offline
manifest.json     lets it be installed as an app
icons/            the app icons
```

There's nothing to build and nothing to install. It's plain HTML, CSS and JavaScript.

### Adding a topic

Each topic is one `M.register({ ... })` block in a file in `topics/`. It has a name, an area, the years it covers, a short explanation, and a `make(level)` function that returns a new random question with:

- `prompt`: the question text
- `kind`: what to type (`number`, `expression`, `fraction`, `ratio`, `inequality`, `pair`, `standard`, `primes`, `roots`, `surd` or `point`)
- `hints`: three hints, each a bit more helpful
- `solution`: the worked solution, one line per step
- `answer`: the final answer as text
- `check`: a function that marks what the student typed
- `diagram`: (optional) a picture drawn with the helpers in `maths.js`

Copy an existing topic and change it. Whenever you change any file, bump `VERSION` at the top of `sw.js` so people who use it offline get the new files.

## Putting it online for free

On GitHub, go to **Settings → Pages**, choose **Deploy from a branch**, pick your branch and the **/ (root)** folder, then click **Save**. After a minute GitHub gives you a link like `https://your-name.github.io/GCSE-Maths-Tutor/`.
