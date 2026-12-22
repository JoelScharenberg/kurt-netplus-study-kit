# Setup, for Claude

Follow this top to bottom in one thread, named "Study desk". That thread stays open for good: it publishes the quiz page, and the page's Submit button wakes whichever thread published it. Read README.md first for the design. Work silently between steps and speak to the learner only where a step says to.

The learner approved these in the setup message: pushing to main of this repo now and from then on, publishing the quiz page privately, and creating the two scheduled tasks. If their message did not say so, ask once before the first of them.

## 1. Check the ground

- Confirm the attached repo is the learner's own copy and is **private**. If it is public, stop and ask them to make it private, because it will hold their results. If it is the original kit rather than their copy, or you cannot push to it, point them to README steps 1 and 2.
- Confirm `/mnt/project-files/` exists and is writable.
- Find the objectives attached to their message, as the PDF or as a finished `N10-009-objectives.md`. If it is missing, ask for it along with the questions in step 2, and link the download in README.

## 2. Ask, in one message

1. What should I call you, and what's your background: your job, any home lab, any certs? (Kurt uses it to pick examples.)
2. Have you studied Network+ before, or is this from zero?
3. Is there an exam date you're aiming for?
4. What time zone are you in, and between what hours should I check for new work? (Default 7 AM to 10 PM.)

Carry on with everything that does not depend on the answers. Write the answers to `context/learner.md`, and one or two sentences of background with no name into the `learner` field of `state/pbq/topics.json`.

## 3. Turn the PDF into the objectives file

If the learner attached a finished `N10-009-objectives.md` instead of the PDF, use it as it is, run the check below for the counts and structure, and skip the writing.

Otherwise write `N10-009-objectives.md`. Item ids are counted from its structure, so the shape matters:

- `# CompTIA Network+ Certification Exam Objectives`, then the exam number and document version.
- `## Exam Domain Weightings` with a table of domain and percentage. They must total 100.
- `## 1.0 Networking Concepts` for each domain, `### 1.1 <objective text>` for each objective, and the PDF's bullets beneath it as a nested `-` list, two spaces per level, in the PDF's order and wording.
- The ports in 1.4 as a table of protocol and port, one row each, ahead of the bullets.
- After the domains, the PDF's hardware and software list. Leave out the acronym list and the legal text.

Check it against the PDF: 5 domains and 25 objectives (8, 4, 5, 3 and 5 by domain), no bullet missing, no bullet at the wrong depth. The quiz page needs nothing from this file, but every other part does, so fix any mismatch now.

Save it to `/mnt/project-files/N10-009-objectives.md`, `objectives/N10-009-objectives.md` and `voice-project/N10-009-objectives.md`. It is CompTIA's document, so it stays in this private repo.

## 4. Put the starting state in place

Copy from the repo to `/mnt/project-files/`:

| From | To |
|---|---|
| `state/missed-bank.json` | `drill/missed-bank.json` |
| `state/voice/plans/drill-session-1-netplus.json` | `drill/voice/drill-session-1-netplus.json` |
| `state/voice/netplus-voice-evidence.json` | `drill/voice/netplus-voice-evidence.json` |
| `state/session-map.json` | `drill/voice/session-map.json` |
| `state/pbq/topics.json` | `pbq/topics.json` |
| `state/quiz/current.json` | `quiz/current.json` |

Create `tutor/`, `practice/`, `quiz/keys/` and `quiz/results/`.

Then write the baseline ledger, `tutor/comptia-network-n10-009-s000-ledger.json`, in the shape the tutor prompt gives under "The state ledger":

- `session_count` 0, `manifest.frozen_at_session` 0, `handoff_mode` "voice", `voice_applied_through` 0, `exam_handoffs_read` empty.
- Every leaf id from the objectives file, each at `NOT STARTED`, or at `UNKNOWN` if they have studied it before. `last_session` 0, `last_taught_session` null.
- Number leaves by position: objective, then bullet, then sub-bullet, such as `1.2.1.4`. In 1.4 the port table rows are the first items. A bullet with children is a heading, not a leaf.
- Counts must agree: `manifest.leaf_count`, `integrity.tracked`, and the number of keys in `states`.

Do not run the tutor's opening sweep. The first opening quiz takes its place.

## 5. Fill in the repo name

In `voice-project/project-instructions-kurt.md`, replace every `OWNER/REPO` with the learner's actual repo. There are three.

## 6. Publish the quiz page

- Publish `quiz-page/index.html` as a new private artifact titled "Net+ Quiz", from this thread. Do not change its design.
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

Run Build in section 14 of the tutor prompt on the baseline ledger, with an entry test as the first test. The weighted rule picks the objective. The quiz is `s001`, tab `opening`, label "Session 1 opening quiz". Write the quiz and its key, point `quiz/current.json` at it, and add session 1 to the session map.

## 8. Create the scheduled tasks

Create both tasks in [setup/scheduled-tasks.md](setup/scheduled-tasks.md), filling in the blanks marked with angle brackets.

## 9. Save, then check

- Mirror the project files to the repo per CLAUDE.md, commit, and push to main.
- Save to project memory: the learner's preferences and background, the quiz page id, the scheduled task ids, the repo name, and that pushing to main is approved.
- Check each of these: the objectives file is in all three places; no `OWNER/REPO` is left in `voice-project/`; `quiz/current.json` points to a quiz that exists; the key is not mentioned in the quiz file; both scheduled tasks are on; main on GitHub has your commit.

## 10. Hand over

One message, in this order:

1. The quiz page link, and that Session 1 opening quiz is on it. Mention that Claude may ask permission the first time the page reads files, submits, or writes a PBQ, and that they should allow it.
2. README step 4 for creating the Kurt voice project, with this text for its instructions, repo name filled in:

```
At the start of every chat, before you reply, silently read these files from my
GitHub repository OWNER/REPO, branch main, folder voice-project/:
project-instructions-kurt.md, voice-drill-prompt-kurt.md, current-plan.json and
N10-009-objectives.md. Follow project-instructions-kurt.md. If GitHub can't be
read, use the copies in this project's files.
```

3. That Kurt has nothing to teach until the opening quiz is graded, so quiz first.
4. Anything that could not be set up, plainly.

## When the first brief comes back

Anthropic's documentation describes the chat GitHub integration as reading files, and does not promise that a chat can write them. Kurt saving his own brief has worked in the setup this kit came from, but confirm it here. After the learner's first voice session, check `state/voice/briefs/` on main and on any `claude/` branch. If nothing arrived, tell them to type `brief` in that chat and paste the result into this thread, and that this is the routine whenever Kurt does not say "Saved."
