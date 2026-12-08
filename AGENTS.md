# Working on Syntaxia

## Purpose and collaboration

Syntaxia is a portable Windows learning app for David and Ashleigh. It teaches
Python through a solo dungeon expedition, with a longer-term goal of building a
small playable Pygame expedition and eventually supporting other languages.
The learner is an apprentice cartographer with a grimoire and a snake companion.

David wants to understand why code works and become a more capable collaborator.
Respect his existing technical experience. Give clear, candid explanations and
brief progress updates. In hint mode, give hints without revealing the solution.
Distinguish brainstorming from authorization to implement changes.

## Start here

- Work from this repository's root. The original installation is
  `D:\tutorme\workshop`, even when a chat opens in an unrelated directory.
  Use the equivalent root in another checkout.
- Inspect `git status`, relevant source, and existing tests before editing.
  Preserve unrelated changes and untracked files.
- Read `CONTENT.md` before writing or revising lessons.
- Older curriculum documents and dated operational notes are historical context.
  Confirm claims against the current source and `content/catalog.json`.
- Update this guide when architecture, publishing, or authoring rules change.

## Application map

The current Windows shell is Rust/Tauri in `src-tauri/src/main.rs`. It launches the
packaged Python service and owns the window and normal save/close flow.
`desktop.py` and `build-desktop.py` are the legacy pywebview implementation.

- `rust_service.py` is the packaged service entry point.
- `server.py` serves the interface, course APIs, and SQLite progress.
- `course_files.py` validates external course descriptors and content.
- `src/app.js` coordinates lessons, CodeMirror, drafts, results, and comparison.
- `src/worker.js` and `src/runner.py` execute exercises in local Pyodide in a worker.
  The Python service does not execute learner submissions on the host.
- `src/tutor-chat.js` and `tutor.py` implement the optional tutor.
- `src/journey.js`, `src/grimoire.js`, `src/appearance.js`, and
  `src/lesson-updates.js` implement their respective features.
- `dist/index.html` and `dist/style.css` are authored interface files.
  `npm run build` bundles JavaScript and copies the local exercise runtime.
- `workshop.course.json` points to `content/catalog.json` and
  `data/workshop.sqlite3`. Preserve these storage paths and the existing Tauri
  identifier for compatibility with installations.

The catalog currently has 10 chapter groups including optional orientation,
with 89 missions. Derive counts from the catalog when adding content. Only Python
has an exercise runner today. Other languages require runtime implementation.

## Protect learner data

Back up before replacing installed binaries or materially changing persistent
data. Use temporary course copies and databases for verification.

The `data` folder holds drafts, completions, snapshots, appearance preferences,
update state, tutor history, and tutor settings. Saved API keys use Windows DPAPI
encryption for the current Windows account. Keeping the folder on the same PC and
account preserves access to a saved key.

- Never publish `data`, learner submissions, databases, chat histories,
  credentials, environment files, private configuration, backups, or QA captures.
- Keep the `.gitignore` protections. Inspect staged paths and stage explicit files
  instead of sweeping unrelated local work into commits.
- Do not print credentials when inspecting settings or diagnosing failures.
- Use dummy keys and mocked provider calls in tests. Live API use requires
  authorization to spend credits.
- Never reset progress to make an update or test pass.
- Report verification accurately. Mocked API responses do not establish live
  tutoring quality. A package test does not establish behavior on another PC.

## Lesson design

Use original content and consistent expedition vocabulary across explanations,
teaching snippets, starter calls, test inputs and labels, expected output,
references, and the Grimoire. Reuse recurring systems such as torchlight, gates,
lifts, routes, field logs, and the supply ledger across related lessons.

1. Stay with one central concept across related exercises.
2. Introduce the operation in plain language, show a small example with observable
   output, and explain how its values change.
3. Leave meaningful work for the learner. If changing the example's variable
   names would solve the assignment, choose a smaller example or another
   calculation.
4. Keep goals, signatures, behavioral requirements, and edge cases visible.
   Place implementation recipes and progressively stronger nudges in collapsed hints.
5. Mark literal Python expressions in prose with backticks. The renderer supports
   inline code spans, rather than arbitrary Markdown or HTML.
6. Keep mission IDs, prerequisites, XP, and helper interfaces stable during
   revisions. Previously earned completions and badges remain earned.
7. Increment a mission version when changing its starter or grading contract.
   Update sample calls, expected behavior, tests, references, and
   `tests/solutions.json` together. An unfinished draft may need adjustment to
   revised output wording, even though its saved code is preserved.
8. Every new chapter needs Grimoire coverage and a transparent square PNG at
   `content/badges/<chapter-id>.png`. Match the existing painted fantasy inventory
   style and check readability in Journey at its small display size.

Grimoire entries unlock automatically through stable mission anchors. Author
them alongside chapters with examples, pitfalls, search aliases, and related
links. Reuse suitable articles instead of duplicating them. Keep reference access
offline and free of API calls.

Grade the visible behavioral contract, including mutation and fresh-object
requirements when specified. Accept equivalent valid implementations. Passing
checks establish tested behavior, not mastery or measured performance.
Failed checks show sample inputs. Reference comparison unlocks after passing.

## Tutor requirements

Hints first is a product rule. Full solutions require an explicit request.
Keep ordinary replies concise and focused on the current question.

User turns retain recent editor snapshots so an earlier diagnosis stays attached
to the code visible at that time. Current code and run results are separate.
Results are marked when they belong to code from before an edit. Preserve these
distinctions, existing histories, and migration compatibility.
Reference discussion is an explicit action.

## Build and verification

Use existing tools where available. Frontend development needs Node dependencies.
Desktop development also needs Python, Cargo, and Windows Tauri prerequisites.
Packaged users need WebView2 but no separate Python, Node, or Rust installation.

- `npm ci` installs locked frontend dependencies in a fresh checkout.
- `npm run build` rebuilds the frontend bundle and exercise assets.
- `npm run test:python` runs backend, curriculum, tutor, and updater checks.
- `npm run test:browser` exercises Foundations using Playwright and Edge.
- Focused checks live in `tests/*-browser.mjs` and `tests/desktop-hooks.mjs`.
  They use temporary learner databases.
- `tests/learning-block-browser.mjs` covers Decisions through Dictionaries,
  including progression, grading, badges, and Grimoire unlocks.
- `.desktop-venv/Scripts/python.exe build-rust.py` rebuilds and installs the Rust
  launcher and packaged service. Back up binaries and close the installed app
  normally before running it.
- `.desktop-venv/Scripts/python.exe package-portable.py` creates a clean Windows ZIP
  in the sibling `releases` folder and checks a fresh extraction.

Building the frontend alone does not update a frozen service EXE.
Scale verification to the change. Documentation does not require rebuilding.
Content changes need curriculum checks and relevant exercise flows. Runtime and
migration changes also need verification through normal app entry points.

## GitHub and lesson updates

The public source repository is https://github.com/lag0matic/Syntaxia.
The updater reads `main` without a GitHub login.

Run `python lesson_updates.py` after editing published course files. It regenerates
`lesson-release.json` with content checksums and requires artwork for every
chapter. Commit that manifest and matching content together.

Syntaxia checks once per local calendar day while open. The manual action is
Settings > Lessons > Check for new lessons. Installation is opt-in, validates
downloads, and backs up old content under `data/lesson-backups`.

This channel updates lessons, the Grimoire, and badges. Application source changes
need a rebuilt desktop package. To update a portable installation, close Syntaxia,
copy new package contents into the existing app folder, replace matching program
files, and retain the existing `data` folder.

Inspect the staged diff before pushing. Publish only authorized files. Verify the
remote commit and disclose any remaining local files, draft compatibility changes,
or unverified behavior in the handoff.
