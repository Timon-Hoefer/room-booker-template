# Room Booker

Room Booker is a tiny web app for booking meeting rooms. It is the example
product of the online course **"Agentic Product Development: From Idea to
Shipped Feature"**.

> **This is the starter.** It is the state of the product *before* the course
> feature is built. The app shows three meeting rooms for today, and nothing can
> be booked yet. In the course you take the feature "Book a meeting room" from
> an idea to a deployed feature.

## What the app does today

- Shows today's date.
- Shows the three meeting rooms Atlas, Birch and Comet with their seats.
- Shows `No bookings yet` for every room.

There is no booking form and no booking logic yet.

## Run the app

Use Git, the GitHub Copilot desktop app and a current [Node.js LTS](https://nodejs.org/en/download) with npm (22 or later). This app has no package dependencies.

```sh
npm start
```

Run the command in this folder. Visit the printed local URL, normally
http://127.0.0.1:8000/. Press Ctrl+C to stop the server. If another copy
is running, stop it before testing this one. Opening src/index.html
directly can prevent the JavaScript modules from loading.

## Use the GitHub Copilot desktop app

In Sessions choose the local folder containing this README. For the main
course exercises select This computer, Current checkout and Interactive.
Compare the branch in Copilot with `git status -sb` in the same folder.
Plan is useful for refinement. Pause before implementation. Inspect Changes,
run the tests independently and keep the final merge decision with a person.

## Run the tests

```sh
npm test
```

The tests run in Node.js and do not need a browser.

## Project structure

```text
.
├── src/                  The app. This folder is what gets deployed.
│   ├── index.html        The page
│   ├── styles.css        The look
│   ├── app.js            User interface only (reads and changes the page)
│   ├── booking.js        Business rules only (pure functions)
│   ├── rooms.js          The fixed list of rooms
│   └── favicon.svg       The browser tab icon
├── tests/                Automated tests (node:test)
├── scripts/serve.mjs     Small local web server for `npm start`
├── AGENTS.md             Instructions for AI coding agents
├── .github/
│   ├── ISSUE_TEMPLATE/   Issue forms: Feature and Story
│   ├── workflows/        CI (tests) and deployment to GitHub Pages
│   ├── pull_request_template.md
│   └── copilot-instructions.md
└── package.json          Only the `start` and `test` commands
```

## The rule: no dependencies, no build step

The app is plain HTML, CSS and JavaScript. There are no npm packages, no
frameworks and no build tools. What is in `src/` is exactly what runs in the
browser. Please keep it that way: it is the reason everyone in the course can
read the code and run it without any setup.

## How this repository is used in the course

1. **Ideas become feature issues.** Capture an idea with the *Feature* issue
   form. One sentence is enough to start.
2. **Features are broken down into story issues.** Each story is small, has
   acceptance criteria and is created with the *Story* issue form.
3. **An AI agent implements stories.** Copilot follows `AGENTS.md`. A person reviews the diff and opens a pull request for each story.
4. **Humans review.** A person checks the pull request against the acceptance
   criteria. The `CI` workflow runs the tests on every pull request.
5. **Merging to `main` deploys to GitHub Pages.** The `Deploy to GitHub Pages`
   workflow runs the tests and publishes the `src/` folder.

## One-time setup in your own repository

- **Enable GitHub Pages:** Settings → Pages → Source: **GitHub Actions**.
  Without this, the deployment workflow fails.
- **Create the labels `feature` and `story`** (Issues → Labels). The issue
  forms can only add labels that already exist in the repository.

## Skills for the agent

A skill is a set of instructions that an AI agent loads when it is needed. It is a
text file `SKILL.md` in a folder under `.agents/skills/`.

This project has no skills yet. In the course you write two of them together with
the agent:

| Skill | Use it to |
| --- | --- |
| `grill-and-split` | question a feature and split it into small story drafts |
| `change-review` | get a report on the changes of a story before a person reviews them |

Call a skill in a new Copilot session, for example: `Use the skill change-review.` If the
agent does not know the skill, write:
`Read .agents/skills/change-review/SKILL.md and follow it.`
