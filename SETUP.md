# Setup, for Claude

Follow this top to bottom in one thread, named "Study desk". That thread stays open for good: it publishes the quiz page, and the page's Submit button wakes whichever thread published it. Read README.md first for the design. Work silently between steps and speak to the learner only where a step says to.

The learner approved these in the setup message: pushing to main of this repo now and from then on, publishing the quiz page privately, and creating the two scheduled tasks. If their message did not say so, ask once before the first of them.

## 1. Check the ground

- Confirm the attached repo is the learner's own copy and is **private**. If it is public, stop and ask them to make it private, because it will hold their results. If it is the original kit rather than their copy, or you cannot push to it, point them to README steps 1 and 2.
- Confirm `/mnt/project-files/` exists and is writable.
- Find the official exam objectives attached to their message, as the vendor's document or as a finished objectives file. If they are missing, ask for them along with the questions in step 2, and link the vendor's own page for them.

## 2. Ask, in one message

1. Which certification and exam code? (Skip this if their message already says it clearly.)
2. What should I call you, and what's your background: your job, any home lab, any certs? (Kurt uses it to pick examples.)
3. Have you studied for this exam before, or is this from zero?
4. Is there an exam date you're aiming for?
5. What time zone are you in, and between what hours should I check for new work? (Default 7 AM to 10 PM.)

Carry on with everything that does not depend on the answers. Write the answers to `context/learner.md`. Then fill in `state/study.json`:

- `cert`: full name and exam code, such as "CompTIA Security+ SY0-701". `short_name`: what people call it, such as "Security+". `exam_code` and `vendor`.
- `short_code`: six characters or fewer, letters, digits and hyphens, for practice exam file names.
- `has_performance_tasks`: true or false, from the vendor's own exam page.
- `learner`: one or two sentences of background, with no name.

## 3. Write the objectives file

Write `objectives.md` from the vendor's document. Item ids are counted from its structure, so the shape matters:

- `# <Cert name> Exam Objectives`, then the exam code and document version.
- `## Exam Domain Weightings` with a table of domain and percentage, totaling 100.
- `## 1.0 <domain title>` for each domain, `### 1.1 <objective text>` for each objective, and the vendor's bullets beneath it as a nested `-` list, two spaces per level, in the vendor's order and wording.
- Lists the vendor prints as a table, such as ports, stay a table with one row per item, ahead of the bullets.
- Any official hardware and software list goes after the domains. Leave out acronym lists and legal text.

Not every vendor lays theirs out this way. Fit it to the same shape:

- **No numbers:** number domains and objectives by their order in the document.
- **More levels, or fewer:** the top level is the domain, the next is the objective, and everything below is nested bullets. An objective with nothing under it is itself one item.
- **Weights given as ranges:** use the midpoints, scaled to total 100, and say so under the table.
- **No weights published:** leave the table out, tell the learner in the hand-over, and treat every domain as equal when choosing objectives. Never make weights up.

If the learner attached a finished objectives file already in this shape, use it as it is.

Check the result against the source: same number of domains and objectives, no bullet missing, no bullet at the wrong depth. If the document is for a different exam code than the learner named, or a version the vendor has retired, stop and tell them.

Save it to `/mnt/project-files/objectives.md`, `objectives/objectives.md` and `voice-project/objectives.md`. It is the vendor's document, so it stays in this private repo.

## 4. Put the starting state in place

First replace `CERT NAME` with the full cert name in `state/missed-bank.json`, `state/voice/study-voice-evidence.json`, `state/voice/plans/drill-session-1.json` and `voice-project/current-plan.json`. Then copy from the repo to `/mnt/project-files/`:

| From | To |
|---|---|
| `state/study.json` | `study.json` |
| `state/missed-bank.json` | `drill/missed-bank.json` |
| `state/voice/plans/drill-session-1.json` | `drill/voice/drill-session-1.json` |
| `state/voice/study-voice-evidence.json` | `drill/voice/study-voice-evidence.json` |
| `state/session-map.json` | `drill/voice/session-map.json` |
| `state/pbq/topics.json` | `pbq/topics.json` |
| `state/quiz/current.json` | `quiz/current.json` |

Create `tutor/`, `practice/`, `quiz/keys/` and `quiz/results/`.

Then write the baseline ledger, `tutor/<slug>-s000-ledger.json`, with the slug and shape the tutor prompt gives in its section on the report and ledger:

- `session_count` 0, `manifest.frozen_at_session` 0, `handoff_mode` "voice", `voice_applied_through` 0, `exam_handoffs_read` empty.
- Every leaf id from the objectives file, each at `NOT STARTED`, or at `UNKNOWN` if they have studied it before. `last_session` 0, `last_taught_session` null.
- Number leaves by position: objective, then bullet, then sub-bullet, such as `1.2.1.4`. Table rows count as items, ahead of the bullets. A bullet with children is a heading, not a leaf.
- Counts must agree: `manifest.leaf_count`, `integrity.tracked`, and the number of keys in `states`.

Do not run the tutor's opening sweep. The first opening quiz takes its place.

## 5. Fill in Kurt's instructions

In `voice-project/project-instructions-kurt.md`, replace every `OWNER/REPO` with the learner's actual repo (there are three) and `CERT NAME` with the cert.

## 6. Publish the quiz page

- Publish `quiz-page/index.html` as a new private artifact titled "<short_name> Quiz", from this thread. The page takes its heading and its PBQ subject from `study.json`, so the file needs no edits.
- Declare these capabilities on it, with this project's own id in `files`:

```json
{
  "comments": {},
  "db": { "rules": [ { "path": "", "read": "owner", "write": "owner" } ] },
  "files": { "project": "<this project's id>" },
  "sample": {}
}
```

- Read the declaration back to confirm all four are stored.
- Save the page's link and id to project memory, along with the fact that this thread owns it.

## 7. Build the first opening quiz

Run Build in section 14 of the tutor prompt on the baseline ledger, with an entry test as the first test. The weighted rule picks the objective. If `has_performance_tasks` is false, tell the learner at hand-over that the PBQ drill tab is extra practice, not something their exam has. The quiz is `s001`, tab `opening`, label "Session 1 opening quiz". Write the quiz and its key, point `quiz/current.json` at it, and add session 1 to the session map.

## 8. Create the scheduled tasks

Create both tasks in [setup/scheduled-tasks.md](setup/scheduled-tasks.md), filling in the blanks marked with angle brackets.

## 9. Save, then check

- Mirror the project files to the repo per CLAUDE.md, commit, and push to main.
- Save to project memory: the learner's preferences and background, the quiz page id, the scheduled task ids, the repo name, and that pushing to main is approved.
- Check each of these: the objectives file is in all three places; no `OWNER/REPO` is left in `voice-project/`, and no `CERT NAME` in `voice-project/` or `state/`; `quiz/current.json` points to a quiz that exists; the key is not mentioned in the quiz file; both scheduled tasks are on; main on GitHub has your commit.

## 10. Hand over

One message, in this order:

1. The quiz page link, and that Session 1 opening quiz is on it. Mention that Claude may ask permission the first time the page reads files, submits, or writes a PBQ, and that they should allow it.
2. README step 4 for creating the Kurt voice project, with this text for its instructions, repo name filled in:

```
At the start of every chat, before you reply, silently read these files from my
GitHub repository OWNER/REPO, branch main, folder voice-project/:
project-instructions-kurt.md, voice-drill-prompt-kurt.md, current-plan.json and
objectives.md. Follow project-instructions-kurt.md. If GitHub can't be
read, use the copies in this project's files.
```

3. That Kurt has nothing to teach until the opening quiz is graded, so quiz first.
4. Anything that could not be set up, plainly.

## When the first brief comes back

Anthropic's documentation describes the chat GitHub integration as reading files, and does not promise that a chat can write them. Kurt saving his own brief has worked in the setup this kit came from, but confirm it here. After the learner's first voice session, check `state/voice/briefs/` on main and on any `claude/` branch. If nothing arrived, tell them to type `brief` in that chat and paste the result into this thread, and that this is the routine whenever Kurt does not say "Saved."
