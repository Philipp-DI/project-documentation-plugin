---
name: document-project
description: Interactive, why-focused project documentation: verify the code, interview the author, gather evidence, draft md/html/pdf.
disable-model-invocation: true
---

Produce documentation of one project scope that records **why** each decision was made, not just what the code does. The author is the source of intent; the code is the source of fact. Where they disagree, the code wins and the disagreement becomes a question.

All state lives in the **session file** `docs/.doc-session.md` (format: [session-file.md](references/session-file.md)). Start every run by reading it if it exists and resume at the first phase not marked done; otherwise create it. Update it at the end of every phase and every interview round, so a run can stop at any point (e.g. waiting on screenshots) and resume days later.

## Phases

### 1. Scope

Settle with the user: which scope (default: the current branch / feature, one ticket), audience (default: reviewer first, future maintainers second), language (default: German; domain terms kept verbatim). Record the ticket/work-item number as plain text; add a link only if the project itself is not already linked to the work item.

Done when scope, audience and language are in the session file.

### 2. Verify

Read every source file in scope. Build a **consumer trace**: for every artifact, find what consumes it.

- dataset columns → layouts (unzip `.docx`; grep `.rdlc` expressions, not just field declarations)
- table fields → pages, reports, code
- procedures, variables → callers
- layouts, settings, options → whether every value is honoured by every consumer
- config/manifest values → uncommitted or unexplained changes (`git status`, `git diff`)

Classify each finding:

- **orphan**: nothing consumes it → cleanup candidate
- **partial**: consumed by some consumers only (e.g. RDLC but not Word) → interview question (intended limitation or gap?)
- **leftover**: template boilerplate, placeholder text, empty folders, mixed-language captions → cleanup candidate
- **surprise**: anything that contradicts the README, notes or commit messages → interview question

Done when every artifact in scope appears in the trace with a consumer or a classification.

### 3. Cleanup

Propose one `chore:` change that removes **orphans** and **leftovers** only. Anything whose deadness depends on intent stays out and goes to the interview. Make the edits, show the diff, then hand over: the user builds, verifies in the target system and commits under their own identity. Bump the version if user-visible options change.

Done when the user confirms the cleanup is committed.

### 4. Interview

Run rounds in the format of [interview.md](references/interview.md) until the **frontier** is empty. Ask about every **partial** and **surprise** from phase 2, and about every decision visible in the code: chosen mechanism vs. the platform's standard one, scope beyond the task, workarounds, defaults. Each answer becomes a **decision record** ([decision-record.md](references/decision-record.md)) in the session file. When an answer contradicts the trace, say so with the evidence and ask again.

Done when every decision in the code has a record with a rejected alternative, and the user confirms shared understanding.

### 5. Evidence

Write a **test matrix** with the user (case, variant, expected result), one row per behaviour the doc claims. Explain each row in one sentence: what the evidence must make visible and why that proves the claim. Drop a row whose proof needs disproportionate test data or cannot be seen in output, and mark the claim "belegt (Code)" with the code reference instead.

Then plan the **shot list**: the smallest set of shots that covers every row. One shot may prove several rows; the matrix gets a "Nachweis" column naming the file(s) per row. Name files `Tnn_<slug>.png` (`.pdf` for multi-page sample output) in `docs/documentation_assets/`; say per shot what to show, where in the system, and which crop is enough. Setup screenshots are optional, only for unusual UI elements.

Hand the shot list over, note the handover time in the session file, and stop. **Intake** on resume:

1. Collect every image newer than the handover time from the user's screenshot folder (Windows Snipping Tool: `%USERPROFILE%\Pictures\Screenshots`) plus any images pasted into the chat.
2. View each one and match it to its row by content.
3. Present a table: source file → target name → rows proven → what is visible, flagging shots that show too much, too little, or something unexpected.
4. After the user confirms, copy them into `docs/documentation_assets/` under the target names and tick the rows.

Check each shot against the expected result, including totals and values that merely look plausible.

When a case fails during capture, the doc waits: diagnose and fix the bug first (instrument the layout or code to see what actually renders), let the user verify and commit the fix, then record it as a decision record and mark the affected rows for retake.

Done when every shot-list file exists.

### 6. Format

Pick one and state the reason in one line; the user confirms:

- **md**: default.
- **html**: more than ~5 images, side-by-side comparisons, diagrams needing layout, or collapsible deep dives. Standalone: start from [html-template.html](references/html-template.html), embed images as base64, and embed PDF evidence as a base64 download link with one sentence on what to check per page.
- **pdf**: only on request, always rendered from the html: `msedge --headless --disable-gpu --print-to-pdf="<out.pdf>" "<file:///…/Dokumentation.html>"`.

### 7. Draft

Write `docs/Dokumentation.<ext>` and rewrite `README.md` as a short entry point (purpose, ticket, setup, link to the doc; ~30 lines). Sections, in order:

1. Aufgabe: the task, verbatim if it exists
2. Lösung im Überblick: object table (object, type, ID, purpose)
3. Entscheidungen: all decision records
4. Einrichtung & Bedienung: everything the user must do before the feature is visible
5. Testnachweis: the test matrix with its evidence
6. Bekannte Einschränkungen
7. Lessons Learned

Every claim cites its source: a file/object, a decision record, or a test row.

### 8. Doubt pass

Re-read the draft against the code and the trace. List every claim without a source, every _what_ without a _why_, every decision record without a rejected alternative, and every "to be verified" marker. Put them to the user as a final interview round, then fix the draft.

Done when the list is empty or each remaining item is consciously accepted as a known gap in the doc.

## Publishing

Documentation of work or customer repos stays local and is committed to the repo by the user. Offer publishing as a claude.ai artifact only for personal repos, and only on request.
