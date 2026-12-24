# Mission tasks: small-polish-for-the-recipe-site-the-chatbot-and-my1mo1dg

- **When:** 2026-12-24T14:07:06.863Z
- **Execution mode:** unified
- **Task file:** small-polish-for-the-recipe-site-the-chatbot-and-1798120746932.md
- **Status:** landing

3 task(s) total.

## Unified execution

- **Order:** repo-ritika-group2-recipe-site -> repo-ritikaverma0-chatbot -> repo-testing-0-crud
- **Reasoning:** Unified mode orders the checklist by dependency-shaped repository layers: shared/core work first, backend/API next, admin/console next, web/UI last, while preserving source order inside the same layer and respecting explicit dependsOn hints.

### Assumptions

- No product clarification is requested mid-mission; missing details are inferred from the nearest existing code pattern.

## repo-ritika-group2-recipe-site: Read the mission documents in full and implement everything they require for the "ritika-group2-recipe-site" repository. Explore the repository first; build, report, and work through your own task list.

- **Status:** landed
- **Repository:** ritika-group2-recipe-site
- **Branch:** af/small-polish-for-the-recipe-site-the-cha-my1mp5c1
- **Commit:** 6a869464
- **Files changed:**
  - public/index.html
  - src/App.js

## repo-ritikaverma0-chatbot: Read the mission documents in full and implement everything they require for the "ritikaverma0-chatbot" repository. Explore the repository first; build, report, and work through your own task list.

- **Status:** landed
- **Repository:** ritikaverma0-chatbot
- **Branch:** af/small-polish-for-the-recipe-site-the-cha-my1mp6ha
- **Commit:** 76078e58
- **Files changed:**
  - app.py
  - dataset.json
  - static/chat.html

## repo-testing-0-crud: Read the mission documents in full and implement everything they require for the "testing-0-crud" repository. Explore the repository first; build, report, and work through your own task list.

- **Status:** built
- **Repository:** testing-0-crud
- **Branch:** af/small-polish-for-the-recipe-site-the-cha-my1mu747
- **Commit:** cf438fb4
- **Files changed:**
  - public/employees.svg
  - public/index.html

## Agent-reported task list

### ritikaverma0-chatbot

- [done] Add 8 pairs to dataset.json
- [done] Create static/chat.html
- [done] Add /chat route chat_page in app.py

### ritika-group2-recipe-site

- [done] Add header (h1 + p) above Main in src/App.js
- [done] Add footer below Main in src/App.js
- [done] Update title and meta description in public/index.html

### testing-0-crud

- [done] Create public/employees.svg
- [done] Replace table with ul#employee-list and CSS
- [done] Add intro section with image, h2 and p
- [done] Update script to render list items
- [done] OpenSpec skeleton

## Submitted documents (verbatim, exactly as received)

### Task: small-polish-for-the-recipe-site-the-chatbot-and-1798120746932.md

````
# Small polish for the recipe site, the chatbot and the employee page

## Goal
Make three small, visible improvements. The recipe site gets a heading and a footer. The chatbot knows more answers and gets a simple chat page. The employee page loses its table and gets a short intro text and a picture. Nothing big is rebuilt.

## Part 1: Recipe site heading and footer
In plain words: The recipe page gets a proper title at the top and a footer at the bottom. The browser tab gets a real name. The recipe tools stay exactly as they are.
Depends on: none
Repositories: ritika-group2-recipe-site
Tasks:
1. In `src/App.js`, inside the `App` component, add a header block above `<Main/>`. It holds an `<h1>` reading "Recipe Site" and a one-line `<p>` reading "Plan your ingredients and servings in one place." Use inline styles only: centered text, a light background colour, some padding.
   Acceptance: `src/App.js` contains the text "Recipe Site" inside an `<h1>`, and `<Main/>` is still rendered once.
2. In `src/App.js`, add a footer below `<Main/>` reading "Recipe Site - 2026", with inline styles: centered text and some padding.
   Acceptance: `src/App.js` contains the text "Recipe Site - 2026" after the `<Main/>` line.
3. In `public/index.html`, change `<title>React App</title>` to `<title>Recipe Site</title>` and change the meta description content to "A simple recipe ingredient planner".
   Acceptance: `public/index.html` contains `<title>Recipe Site</title>` and no longer contains `<title>React App</title>`.
Done when:
- `src/App.js` renders a header with "Recipe Site" and a footer with "Recipe Site - 2026" around `<Main/>`.
- `public/index.html` has the title "Recipe Site".
- `src/main.js` and `src/serving.js` are not changed.
- `package.json` is not changed.

## Part 2: Chatbot with more answers and a simple chat page
In plain words: The chatbot learns a few more everyday answers. It also gets a small web page where you can type a message and see the reply, so you no longer need the console.
Depends on: none
Repositories: ritikaverma0-chatbot
Tasks:
1. In `dataset.json`, append 8 new objects with the same two keys, "question" and "answer". All questions must be lowercase with no punctuation, because `first.get_data` lowercases the user text and compares it exactly. Add these pairs:
   - "good morning" -> "Good morning! Hope you have a lovely day."
   - "good night" -> "Good night! See you tomorrow."
   - "thank you" -> "You're welcome!"
   - "thanks" -> "Happy to help!"
   - "help" -> "Try saying hello, asking my name, or saying bye."
   - "what can you do" -> "I can answer a few simple questions from my list."
   - "who made you" -> "I was built as a small Flask chatbot project."
   - "how old are you" -> "I'm brand new, so I'm very young!"
   Acceptance: `python -c "import json; print(len(json.load(open('dataset.json'))))"` prints 13.
2. Create `static/chat.html`. It is plain HTML with inline style and script. It has a title "ChatBot 101", a message area, a text input and a Send button. On Send it calls `fetch("/", {method: "POST", headers: {"Content-Type": "application/json"}, body: JSON.stringify({message: text})})` and shows the `response` field of the reply in the message area. If the call fails, it shows "Could not reach the chatbot."
   Acceptance: `static/chat.html` exists and contains the strings "POST" and "response".
3. In `app.py`, add a new GET route `@app.route('/chat', methods=['GET'])` with a function named `chat_page` that returns `app.send_static_file('chat.html')`. Do not change the existing `home` and `chat` functions or their routes.
   Acceptance: `python -m py_compile app.py` passes, and `app.py` still contains `return "✅ Chatbot API is running. "`.
Done when:
- `dataset.json` holds 13 question-and-answer pairs and is valid JSON.
- `static/chat.html` exists with an input, a Send button and a message area.
- `app.py` registers the `/chat` route in the function `chat_page`.
- The `GET /` and `POST /` routes in `app.py` are unchanged.
- `chatbot.py` is not changed.

## Part 3: Employee page without the table, with text and a picture
In plain words: The employee page no longer shows a table. It gets a short welcome text and a picture. The employees show as a simple list, and Add and Delete still work.
Depends on: none
Repositories: testing-0-crud
Tasks:
1. Create `public/employees.svg`. It is a small hand-written SVG picture, about 400 by 200, of three simple person shapes in a row on a light background. It needs no external files.
   Acceptance: `public/employees.svg` exists and starts with `<svg`.
2. In `public/index.html`, remove the `<table>` element with its `<thead>` and `<tbody id="employee-rows">`. Remove the CSS rules for `table`, `th` and `td`. In the same place, add a `<ul id="employee-list"></ul>` and a few CSS rules for it: no bullets, a bottom border on each item, and the Delete button pushed to the right.
   Acceptance: `public/index.html` contains no `<table`, `<th` or `<td` text, and contains `id="employee-list"`.
3. In `public/index.html`, above the form, add an intro section. It has an `<img src="/ui/employees.svg" alt="Illustration of the employee team">`. Under it is an `<h2>` reading "Welcome to Employee Management" and a `<p>` reading "Keep your team in one place. Add a new employee, see who is on the team, and remove people who have left."
   Acceptance: `public/index.html` contains `/ui/employees.svg` and the text "Welcome to Employee Management".
4. In `public/index.html`, change the script. The line `const rows = document.getElementById("employee-rows");` becomes `const list = document.getElementById("employee-list");`. In `loadEmployees`, build one `<li>` per employee. Its text is `name - department - salary`, set with `textContent`. It also holds the existing Delete button, which still calls `deleteEmployee(emp.id)`. Set `list.innerHTML = ""` before filling the list.
   Acceptance: the script still contains `"/api/employees"`, `deleteEmployee`, `res.status === 200 || res.status === 201` and `body.data`.
Done when:
- `public/index.html` contains no table markup.
- The page shows the intro text and the picture `/ui/employees.svg`.
- Employees show as a list, each with a Delete button, and the Add button and form still exist.
- The footer still reads "Employee Management - 2026".
- `server.js` and `package.json` are not changed.
---

## Also: initialize OpenSpec for ritika-group2-recipe-site, ritikaverma0-chatbot, testing-0-crud

Octopus adds this task automatically because this repository has no `openspec/` directory. It is a small, separate piece of work that rides along with the mission above rather than running on its own.

Before doing anything, check for yourself: if `openspec/` already exists now, the work is done - say so plainly and change nothing. Otherwise create the minimal skeleton: an `openspec/specs/` directory. Empty is fine; specs are added as real work happens and are never generated wholesale upfront. Do not write capability specs in this task.

STAY NARROW: this task may only create files under `openspec/`. Do not touch, format or "improve" anything else, even something obviously wrong nearby. It is an addition to somebody else's mission and must not enlarge that mission's diff beyond one directory.

If the rest of this mission fails, this task failing with it is fine. It is the least important thing here.

## Pre-flight amendments (auto)

_This plan was written against `c458c498d4` and checked against `c458c498d4` right before the mission started. The plan above is unchanged; these notes are what changed since. Follow them where they differ from the plan._

- Re-check against the current code before doing this: assumption A4 no longer holds: The chatbot's new page lives at `/chat` and uses the existing `POST /` route, so the existing API is unchanged ()..
- Re-check against the current code before doing this: assumption A8 no longer holds: Each repository's remote host and push rights were not confirmed in this chat. This plan assumes each pushes to its own current remote ()..

### Assumptions that no longer hold

- A4: The chatbot's new page lives at `/chat` and uses the existing `POST /` route, so the existing API is unchanged (). (testing-0-crud: not found)
- A8: Each repository's remote host and push rights were not confirmed in this chat. This plan assumes each pushes to its own current remote (). (testing-0-crud: not found)

### Context that changed (read it; no task changes because of it)

- `testing-0-crud:server.js`

```diff
--- a/server.js
+++ b/server.js
@@ -29,4 +29,5 @@ const swaggerDocs = swaggerJsdoc(swaggerOptions);
 
 app.use(express.json());
+app.use("/ui", express.static("public"));
 app.use("/api-docs", swaggerUi.serve, swaggerUi.setup(swaggerDocs));
 

```

````

### Scope: small-polish-for-the-recipe-site-the-chatbot-and-1798120746932-scope.md

```
# Small polish for three repositories - scope

**Repositories:** ritika-group2-recipe-site, ritikaverma0-chatbot, testing-0-crud

## In scope
- ritika-group2-recipe-site: `src/App.js` (header and footer) and `public/index.html` (title and description).
- ritikaverma0-chatbot: `dataset.json` (8 new pairs), a new `static/chat.html`, and one new route in `app.py`.
- testing-0-crud: `public/index.html` (table replaced by a list, intro text, picture) and a new `public/employees.svg`.

## Out of scope
- Any change to recipe logic in `src/main.js` and `src/serving.js`.
- Any change to the chatbot matching logic in `chatbot.py`, such as ignoring punctuation or fuzzy matching.
- Any change to `server.js` or the employee API routes.
- A database, new packages, automated tests, a design overhaul, deployment, and the Swagger notes.
- Recipe-site images.

## Constraints
- Keep every change small. Use plain HTML, inline style and script, and no new dependencies in `package.json` or in a Python requirements file.
- Each part touches only one repository, and the three parts are independent.
- Checks are by reading the code, plus `python -m py_compile app.py` and the JSON load check for the chatbot.

## Assumptions I made
- testing-0-crud work is built on the existing mission branch `mission/employee-management-home-page-with-add-and-delet-mxzzez7l`, because the `/ui` page exists only there and not on main (core) (check: grep "express.static" present in server.js).
- "Remove the table" means replacing it with a simple list, not removing the employee list entirely. This keeps Add and Delete usable (core) (check: grep "<table" present in public/index.html before the change).
- The picture is a small hand-written SVG file made by the mission, not a photo. This avoids binary files and outside links.
- The chatbot's new page lives at `/chat` and uses the existing `POST /` route, so the existing API is unchanged (check: grep "methods=\['POST'\]" present in app.py).
- The new chatbot answers and the recipe heading texts are plain placeholders that can be edited later.
- The recipe site gets no image, because you asked only for a frontend update there.
- The earlier manual checks for the employee page, such as "bordered table with Name, Department, Salary columns", become out of date after Part 3. That is expected.
- Each repository's remote host and push rights were not confirmed in this chat. This plan assumes each pushes to its own current remote (check: grep "app.run" present in app.py).
```

### Scope: small-polish-for-the-recipe-site-the-chatbot-and-my1mo1dg-repo-selection.md

```
# Repositories and branches this was planned against

The planning conversation that produced this mission read exactly these repositories, on exactly these branches:

- `ritika-group2-recipe-site` on branch `main`
- `ritikaverma0-chatbot` on branch `main`
- `testing-0-crud` on branch `mission/employee-management-home-page-with-add-and-delet-mxzzez7l`

That is what the task and scope above were written against. Where this mission lands its own work is decided separately by the mission itself - this section is about what was READ, not where anything is written.

If something in the task does not match what you find in a repository, the branch is the first thing to check: the plan may have been written against a different one from the one you are working in, and saying so is far more useful than quietly building against whichever code is in front of you.
```

### Scope: small-polish-for-the-recipe-site-the-chatbot-and-my1mo1dg-preflight.md

```
## Pre-flight assumption checks (auto)

- Holds - A1: testing-0-crud work is built on the existing mission branch `mission/employee-management-home-page-with-add-and-delet-mxzzez7l`, because the `/ui` page exists only there and not on main  (). (testing-0-crud: found: server.js:31:app.use("/ui", express.static("public"));)
- Holds - A2: "Remove the table" means replacing it with a simple list, not removing the employee list entirely. This keeps Add and Delete usable  ( before the change). (testing-0-crud: found: public/index.html:40:        <table>)
- NO LONGER HOLDS - A4: The chatbot's new page lives at `/chat` and uses the existing `POST /` route, so the existing API is unchanged (). (testing-0-crud: not found)
- NO LONGER HOLDS - A8: Each repository's remote host and push rights were not confirmed in this chat. This plan assumes each pushes to its own current remote (). (testing-0-crud: not found)
```
