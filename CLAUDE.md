# Cert study project: standing rules

This repo runs one person's study system for one IT certification. `state/study.json` says which one. README.md explains the whole design. If `objectives/objectives.md` does not exist yet, setup has not run: follow SETUP.md.

## Which file runs what

Always use the highest version number in each folder. Read the whole file before running it.

| The learner wants, or the moment is | Run |
|---|---|
| A quiz was submitted, or a quiz is due | `tutor/tutor-prompt-*-kurt.md` section 14, then the builder |
| A typed tutor session in chat | `tutor/tutor-prompt-*-kurt.md` with the objectives, newest ledger, report, handoff and voice evidence |
| Kurt's brief arrived (repo or pasted) | `voice/voice-drill-builder-*.md` |
| "Build me a practice exam" | `practice-engine/universal-practice-engine-*.md`, see Practice exams below |
| A practice exam was submitted | The engine grades it, then builder section 10 |

## Where things live

Prompts live in this repo only. Study state is worked on in the project's shared files, under `/mnt/project-files/`, and mirrored here after every change:

| Working copy in `/mnt/project-files/` | Mirror in this repo |
|---|---|
| `study.json` | `state/study.json` |
| `objectives.md` | `objectives/` and `voice-project/` |
| `drill/missed-bank.json` | `state/missed-bank.json` |
| `drill/voice/drill-session-N.json` | `state/voice/plans/`, and the newest also as `voice-project/current-plan.json` |
| `drill/voice/study-voice-evidence.json` | `state/voice/` |
| `drill/voice/session-map.json` | `state/session-map.json` |
| `tutor/` (ledgers, reports, handoffs, chat bundles) | `state/tutor/` |
| `quiz/` (`current.json`, `sNNN.json`, `keys/`, `results/`) | `state/quiz/` |
| `pbq/topics.json` | `state/pbq/` |
| `practice/` | `state/practice/` |

The quiz page reads the project files, never the repo. Pull before every push. Push straight to main: the learner approved this at setup, and nobody reviews this repo. Kurt also commits here, so merge, never force-push. If a brief lands on a `claude/` branch, merge it to main.

## Rules that hold everywhere

- **The flow:** opening quiz, Kurt teaches those misses first and then reviews, closing quiz, next opening quiz right away. Review that is still open never holds up new material.
- **A new practice exam's misses go to the top of Kurt's list,** ahead of opening quiz misses. Once Kurt has covered them, they are ordinary review.
- Only the tutor's tests verify or master anything. Voice never does.
- Never replace a quiz or exam form the learner has started.
- Never tell the learner what Kurt will open with, and never ask them to move, paste or sync files unless a save failed.
- When giving counts, keep new terms and review terms separate.
- Never use clock words about the study schedule, such as "tonight" or "tomorrow." Say "next."
- Distances are in feet and miles, in quizzes, plans and exams.
- Prompts change only after the learner approves. Make a new version beside the old one, and copy a new voice prompt over `voice-project/voice-drill-prompt-kurt.md`.
- Check facts that can change against current sources. Never invent an answer key.
- `context/learner.md` holds the learner's background. Use it to pick examples.

These are the kit's defaults. The learner can change any of them.

## Practice exams

Follow the engine in full. Where the exam has performance-based tasks, its section 9.3 rules for simulation-style tasks are requirements. Where it has none, the engine leaves them out. On top of it:

- Publish the form as a private artifact with the database capability, so nothing has to be copied by hand. Autosave answers to db doc `state/<code>-f<N>`, and on Submit or when time runs out save the Markdown export to `results/<code>-f<N>`. Keep the copy and download buttons as a fallback.
- Save the form, sealed key and engine ledger in `practice/`, named `<code>-f<N>.html`, `<code>-f<N>-key.md`, `<code>-s<N>.md`. The short code is `short_code` in `study.json`. Never show or summarize the key before the form is graded.
- To grade, read `results/<code>-f<N>` from the page's database, save it as `practice/<code>-f<N>-res.md`, grade under the engine, write `<code>-f<N>-debrief.md` and the next ledger, then run builder section 10.
