# Project1-355 Movie Streaming Website

# Movie Streaming Website (CSCI 355 Group Project)

A movie browsing/streaming front-end built collaboratively by five contributors for CSCI 355 — genre-based browsing, live search, a movie-selection interface, and a checkout page mockup — backed by real design documentation (wireframes and a whitepaper), not just code.

---

## Pages

- **`index.html`** — home page with an intro, live search bar, and a checkbox-based movie selection list
- **`action.html`**, **`comedy.html`**, **`documentary.html`**, **`drama.html`**, **`horror.html`** — genre pages, each a table of movies with poster image + YouTube trailer link, description, release year, and rating
- **`contacts.html`** — a contact form (name, email, message textarea)
- **`shoppingCart.html`** — a checkout page mockup

**Real content, not placeholders:** ten actual movies are featured across genres — Spider-Man (2021, 9.7/10) and The Northman (2022, 8.1/10) under Action, plus Deadpool 2 and Rush Hour; A Star Is Born and The Notebook under Drama; The Last Dance and The China Hustle under Documentary; It (2017, 8.7/10) and Us (2019, 7.2/10) under Horror — each with a real plot summary, polaroid-style poster styling, and a linked trailer.

---

## Interactive JavaScript (`script.js`)

- **Dropdown genre menu** — `myFunction()` toggles the genre dropdown, with a `window.onclick` handler that closes it when the user clicks anywhere outside the button
- **Live search** — `search_movie()` filters the visible movie list in real time: it reads each list item's `<h3>` title, uppercases both the title and the search input, and hides any item whose title doesn't contain the search substring
- **Contact form** — `sent()` shows a simulated confirmation alert ("Thanks for reaching out...") when the send button is clicked; no real backend submission
- **Checkbox selection tracker** — `getCheckboxValue()` is meant to report which of the 10 movies a user has checked

**A real bug I verified directly from the source:** `getCheckboxValue()` checks all 10 movie checkboxes using an **`if` / `else if` chain**. Because of `else if`, only the *first* checked box in declaration order (Spider-Man → Northman → Deadpool → Rush Hour → A Star Is Born → Notebook → Last Dance → China Hustle → It → Us) ever actually gets reported — if a user checks three movies, the function silently reports only the earliest one in that list and drops the other two, with no error or indication anything was missed. The Deadpool branch also has clear leftover debugging code that never got cleaned up: a stray `document.write(res)` call and a `console.log("spider checked")` message that doesn't even match the branch it's in.

---

## Checkout page (`shoppingCart.html`)

Built with Bootstrap 4.3.1 and Font Awesome 5.8.1. Includes four feature cards (online payment, 4K streaming, quality assurance, weekly rental periods) and a cart summary section — but the total is hardcoded to display **$0.00** always, with no actual cart state, item list, quantity, or working checkout logic behind the "Check Out & Start Streaming" button. It's a visual mockup of a checkout flow rather than a functioning one.

---

## Design documentation

Unlike most of the coursework in this portfolio, this project has real planning artifacts alongside the code: `CSCI 355 Wireframe.pdf`, `White paper.pdf`, and `gray paper.pdf` — evidence of a design-first process rather than jumping straight to implementation.

---

## What this repo demonstrates

- Multi-page site architecture with genre-based content organization and shared navigation
- Real-time client-side search/filtering via direct DOM text matching (no framework)
- Working with third-party component libraries (Bootstrap, Font Awesome) in a vanilla HTML/CSS/JS project
- Collaborative group development — five contributors on a shared front-end codebase, coordinating on shared files like `script.js`
- Full project lifecycle documentation: wireframes and a whitepaper produced alongside the actual build
- An honest, verified read of real bugs left in the code — an `else-if` chain that silently drops all but one checkbox selection, and debugging leftovers (`document.write`, a mismatched `console.log`) that never got removed before submission


