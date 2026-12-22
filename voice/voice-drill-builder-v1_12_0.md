# Voice Drill Builder (v1.12.0)

This is the between-sessions half of the voice drill. The live half is the voice drill prompt (voice-project/voice-drill-prompt-kurt.md), which runs in a separate chat, asks the questions, and ends by writing a VOICE DRILL BRIEF. This spec is for Claude inside the Net+ study project. Run it at these moments:

- **After a tutor session** that wrote a handoff file (`*-sNNN-handoff.json`). Build the voice plan straight away so the learner can drill by voice whenever they are next free. The usual rhythm: a typed tutor session (entry test or closing test, then handoff), voice drill with the coach afterward, then the next tutor session, whenever the learner sits down for each. Never describe this rhythm, in a plan or a reply, by time of day or by day.
- **When a new VOICE DRILL BRIEF appears.** The voice coach saves it to the repo at state/voice/briefs/drill-session-<N>-netplus-brief.md, and a scheduled check in this project runs this spec when a new one lands (section 8). The learner can also paste one here. Update the record, feed the results to the tutor and the drill page, surface any audit (section 9), and build the next plan.
- **When a graded practice exam appears** in the project folder practice/. Turn its misses into an exam handoff and rebuild the plan so they lead it (section 10).

**Everything open stays open.** A topic is open from the moment a test, quiz, or exam hands it over until voice has taught it. Every plan carries every open topic. Never split open topics across plans or hold some back for a later plan to keep a session short. The learner ends a session whenever they like, and whatever was not reached is simply still at the front of the next plan. Never describe open topics as "not in this session" or "waiting for the next plan."

**The daily flow.** Opening quiz, then Kurt: Kurt goes over everything missed on that opening quiz first, then reteaches the review entries for as long as the learner has time. Then the closing quiz: the closing test on that day's opening quiz topics, followed by re-checks on everything else voice has taught. Then the next opening quiz. Plans put the newest untaught misses at the top of teach: a new practice exam's entries first in the first plan after it, otherwise the newest opening quiz's misses. Exam entries voice has already gone over and that did not stick are review, behind the newest opening quiz's misses.

**Rhythm.** The weekly practice exam brings in the most new material at once, so the voice session right after it is a long one with a full brief. The voice sessions in between are shorter top-ups. Both work from the same complete plan; the length is the learner's call, never a cap in the plan.

**Numbering.** The plan file number is the voice session it is for. If the newest plan has not been used yet (no brief has come back for it), rebuild it in place under the same number. Otherwise write the next number.

**Who owns what.** The tutor ledger is the only record of competency (NOT STARTED through MASTERED), and only the tutor writes it. The voice record in the state file is scheduling data for the voice drill and nothing more. Voice results reach the tutor through the voice evidence file, which the tutor reads under VOICE DRILL EVIDENCE in the tutor prompt: a voice miss on something verified makes the tutor check it first, a voice right can clear a term flag or line an item up for mastery, and nothing the voice drill does ever sets a tutor state on its own.

State files live in the project folder drill/voice/, and are mirrored to the learner's own GitHub repo (section 7).

## 1. Inputs

1. **The brief,** from the repo's state/voice/briefs/ folder or pasted. Its plan_file and session say which state file it answers.
1a. **The newest tutor handoff file,** `*-sNNN-handoff.json`. Its entries are the tutor's misses, already routed voice or page, each with a key, what the learner said, the misconception, and teach text.
2. **The latest state file,** drill/voice/drill-session-N-netplus.json, with the highest N. If the brief's plan_file names a different file, use the one named and tell the learner in one line.
3. **N10-009-objectives.md,** for term names and objective numbers.
4. **drill/missed-bank.json,** the missed-question bank behind the drill page.
5. **The newest tutor ledger and session report** (`*-sNNN-ledger.json` and `*-sNNN-report.md`, highest NNN), if any exist in the project. The ledger's states decide what the voice plan drills and skips (section 4). Its ids are joined to term names through the objective list, the same way the tutor joins them.
6. **drill/voice/netplus-voice-evidence.json,** the running file of voice results for the tutor. Create it on the first brief if it is missing.
7. **Practice exam handoff files,** practice/*-f<N>-handoff.json, written under section 10. Their voice entries not yet taught or re-tested still belong in teach.
8. **Drill page results,** optional: the artifact db doc progress/learner, on the Net+ Quiz page, read with db_get, for topics still being missed on the page.

If the brief has session 0 (no state file was used), treat it as session 1 of a fresh record.

**Interim briefs.** A brief with "record: interim" is a mid-session save. Record it, but never rebuild or renumber the plan from it. A later brief for the same session replaces it: undo nothing by hand, re-apply the record from the newer brief alone, then build the plan. Never treat an interim brief as final.

## 2. Update the record

The record is the bookkeeping half of the state file. Apply every ASKED line, in order, to record.terms, using the term name exactly as written. If a name does not match, match it to the objective list term it clearly means and keep the objective list spelling.

Levels run 0 to 3:

- **right:** level 0 goes to 1. Level 1 goes to 2 only if at least eight other questions came between this answer and its last correct answer (count lines in the brief, or treat a later session as enough). Level 2 goes to 3 only in a later session than the one that reached 2. Set last_correct_session.
- **partial or hint:** level unchanged.
- **wrong or pass:** level 0, misses plus 1. last_correct_session is kept.
- **unresolved:** set last_session only.
- Every asked term gets last_session set to this session.
- **hammer** turns on when a term is missed in two different sessions, missed twice in one session, or the learner said "hammer" for it. It turns off at level 3.
- **dug:** set to this session for every TAUGHT line.
- **STEERING:** "skip" or "never ask" adds the term to record.skipped_terms. "Fresh" adds an entry to record.fresh_requests. "No ports" is session-only and is not carried.
- **NOTES:** merge into record.notes, at most five lines, dropping stale ones.
- **OFF PLAN** terms are recorded like any other term. If the answer the coach graded against looks wrong, fix the key in the next plan and tell the learner.

Carry every earlier term forward. Never drop or shrink the record.

## 3. Feed the rest of the project

- **Missed-question bank.** Add a source to drill/missed-bank.json with id voice-sNNN (session number, three digits), date, kind "voice", and label "Voice drill session N". For every wrong, pass, or hint line, append a miss (source, asked, said) to the matching topic, or add a new topic with key, explain, and 3 to 4 multiple-choice questions, following the file's how_to_update field. Partial answers are not bank misses. The drill page reads the file live, so no republish is needed.
- **Voice evidence file for the tutor.** Append one entry per TAUGHT line, with result "taught" and form "teach", and one entry per ASKED line except unresolved ones:
  `{ "voice_session": N, "date": "YYYY-MM-DD", "after_tutor_session": <session_count of the newest tutor ledger, or 0>, "term": "<objective list spelling>", "obj": "1.4", "id": "<tutor leaf id, or null if not known>", "result": "right", "form": "describe", "said": "<their words, for anything but right>" }`
  OFF PLAN lines go in too when the term is on the objective list. Never edit or remove earlier entries: the tutor tracks what it has read by voice_session. Keep the file's top level as `{ "evidence_version": "1.0.0", "cert": "CompTIA Network+ N10-009", "entries": [ ... ] }`.
- **Never edit the tutor ledger or report.** In the reply to the learner, name any item that will open their next tutor session as a check-first item (a voice miss on something the ledger has at VERIFIED or MASTERED).

## 4. Build the next plan

The plan is the half the coach uses. Write it fresh each time.

- **teach,** every open entry, with no cap, built from the newest handoff file and every earlier handoff (tutor or exam) whose entries are still untaught:
  - Take every entry with route "voice", in the handoff's order, and copy term, obj, kind, key, said, misconception, and teach exactly as the tutor wrote them. Add id.
  - Leave out any entry the voice record shows was already taught (a TAUGHT line) after that handoff was written, and any the tutor has since tested again.
  - **Confirm a reteach before teaching it again.** For each reteach, check where the miss came from: the handoff's said line, the evidence file, and the record. If the miss is thin (one miss with a right answer by voice since, or a said line that does not clearly show a miss), do not put it in teach: put it in the queue as a quick check, status "missed", and carry the handoff's key. A wrong on that check puts it back in teach in the next plan.
  - **Order: new material first, then review, grouped by topic.** Put the handoff entries for the tutor's current arc objective (the newest material) first, in the handoff's order. Then carried-forward teach entries from the previous plan that were skipped or never reached, and any other handoff entries, grouped by objective so each objective's entries sit together. The coach finishes the teach list in this order before touching the queue (voice prompt v2.5.0 and later), so this order is the order the learner hears it.
  - **Exam entries.** In the first plan built after a practice exam, every voice entry from its exam handoff leads teach, ahead of everything above, opening quiz misses included, grouped by objective in objective order. A practice exam proves what they do not know, exactly like an opening quiz, so its untaught entries go first. In later plans, exam entries still untaught are carried-forward entries, in objective order. Entries the tutor carried onto its own handoff keep `source` and count as exam entries. One entry per leaf: drop a duplicate from a tutor handoff and keep the newer key and said.
  - No cap. Put every open entry in, in the order above. Tell the learner how many teach entries the plan holds, since the tutor will not run its closing test until they are taught.
  - Page entries never go in teach. Once the tutor has taught them (TAUGHT or above in the ledger), add their vocabulary to the queue.
  - Without a handoff file, teach is an empty list.

- **scope:** the objectives the learner is studying now. Use the tutor's current domain when a tutor report exists, otherwise the domain the record has reached. Widen to everything already taught once a domain is mostly at level 2 or above.
- **summary:** two or three plain sentences: how many terms in scope, how many at level 3, how many never asked, and the main weak spot.
- **queue,** 30 to 40 entries, in this order of priority, mixing objectives so no objective runs more than four in a row:
  1. Tutor items whose last_miss is "term" and which are not already in teach. A right on a describe or define question clears the flag in the tutor, so ask these in describe form.
  2. Hammer terms and anything missed last voice session, spaced so none sit next to each other.
  3. Tutor items at VERIFIED with no voice right since their verified_session. A right lines them up for the tutor's next mastery check.
  4. Tutor items at TAUGHT or IN PROGRESS. A right lets the tutor skip its warm-up and re-check straight away.
  5. Missed or pending topics in missed-bank.json, inside scope.
  6. Voice level 1 and level 2 terms due for spacing, by the level rules in section 2.
  7. Terms the tutor has not taught yet, in objective list order after record.cursor, only to fill the queue. Prefer the tutor's next arc objective, from line one of the report's next_session_plan.
  Without a tutor ledger, skip 1, 3 and 4.
- **Each queue entry:** term (objective list spelling), obj, id (tutor leaf id, or null), status ("new", "missed", "level 1", "level 2", "level 3"), key, and avoid when the name gives the answer away. **Every term whose name states its job needs an avoid line** listing the giveaway words, such as controller (control, manage), Layer 3 Network (network, subnets, between networks), or network access control (access, control). The same goes for teach entries. Never leave avoid off such a term. The key is a short spoken-friendly answer the coach grades against: what it is, what sets it apart, and the port only when it has one. Never use meters or kilometers, anywhere. Give every distance in feet or miles, converting any metric figure (100 meters is about 328 feet). This holds for keys, teach text, and anything else written into a plan or handoff. Check every key against the objective list and current CompTIA usage. If you are not sure of a fact, look it up or leave the term out.
- **off_limits:** record.skipped_terms, tutor items at MASTERED, the tutor ledger's deferred ids, and anything that cannot be asked aloud. Mastered material is never drilled by voice, so the learner is not repeating what they already own.
- **remaining:** in-scope terms never asked, grouped by objective.
- **watch:** at most five short lines from record.notes, failure_mode lines, and bank explains, about what the learner confuses.

Update record.cursor to the last new term that went into the queue.

## 5. Write and hand back

- Save as drill/voice/drill-session-<N+1>-netplus.json, where N is the session just finished. Keep every key in the schema below, nothing added.
- Check silently: valid JSON, the session number matches the filename, no carried term went missing, every queue key reads correctly.
- Mirror the new plan to the repo (section 7).
- Reply to the learner in a few lines: what they got right, what they missed, what changed in the bank, which items their next tutor session will check first, and which term flags the tutor will clear. Attach the new state file. The voice coach reads the plan from GitHub main at the start of each chat, so nothing needs syncing, pasting, or uploading.

## 6. State file schema

```json
{
  "builder_version": "1.12.0",
  "cert": "CompTIA Network+ N10-009",
  "slug": "netplus",
  "objectives_source": "N10-009-objectives.md",
  "session": 2,
  "built": "YYYY-MM-DD",
  "plan": {
    "scope": "Domain 1, Networking Concepts (1.1 to 1.8)",
    "summary": "Plain sentences.",
    "teach": [
      { "term": "Question users", "obj": "5.1", "id": "5.1.1.2", "kind": "term", "key": "Getting the user's account in their own words with open-ended questions. Part of step 1, identify the problem.", "said": "hear them out", "misconception": "", "teach": "Spoken teaching text from the tutor." }
    ],
    "queue": [
      { "term": "Syslog", "obj": "1.4", "id": null, "status": "missed", "key": "Central log collection. UDP 514.", "avoid": "log" }
    ],
    "off_limits": [],
    "remaining": { "1.5": ["Coaxial cable"] },
    "watch": ["Short note."]
  },
  "record": {
    "sessions_done": 1,
    "exams": [ { "form": 1, "date": "YYYY-MM-DD", "handoff": "practice/N10-9-f1-handoff.json", "entries": 34 } ],
    "cursor": { "objective": "1.4", "last_term": "Syslog" },
    "terms": {
      "Syslog": { "obj": "1.4", "level": 0, "misses": 1, "last_session": 1, "last_correct_session": null, "hammer": false, "dug": null }
    },
    "skipped_terms": [],
    "fresh_requests": [],
    "notes": [],
    "briefs": [ { "session": 1, "date": "YYYY-MM-DD", "asked": 24, "right": 15, "wrong": 6 } ]
  }
}
```

## 7. The repo mirror (stable names)

The learner's own private GitHub repo (the one attached to this project) holds every prompt version and a copy of the study state. The voice coach reads the repo folder voice-project/ from GitHub main at the start of each chat. It uses **stable file names** so the learner never re-picks or moves files:

- voice-project/voice-drill-prompt-kurt.md: a copy of the current Kurt voice prompt.
- voice-project/current-plan.json: a copy of the newest drill-session-N-netplus.json.
- voice-project/N10-009-objectives.md and project-instructions-kurt.md.

Versioned originals stay in voice/ and state/voice/plans/.

After writing a plan:

1. Pull first, since the voice coach also commits to the repo. A brief may land on a claude/ branch instead of main: merge it to main.
2. Copy the plan to state/voice/plans/ under its numbered name and to voice-project/current-plan.json.
3. Copy the evidence file to state/voice/, any new tutor ledger, report, and handoff file to state/tutor/, and drill/missed-bank.json to state/missed-bank.json.
4. Commit with a message like "Voice plan 3 after voice session 2" and push to main.

When a prompt version changes, copy it over the stable name in voice-project/ in the same commit. Nothing is needed from the learner.

If the repo is not attached, skip this, attach the plan to the reply, and say so.

## 8. The automatic check

A scheduled task in this project checks the repo for briefs it has not processed. A brief is processed once its session appears in the newest plan's record.briefs. For each unprocessed brief, oldest first, run this spec in full, push, and post a short reply to the learner in the project: what they got right and missed, how many teach entries are still open, and any audit items (section 9). If nothing is new, do nothing and say nothing.

## 9. The audit

Both prompts keep a silent audit and write it at the end: the voice brief's AUDIT part, and the tutor report's prompt_audit field. When either holds anything other than "none":

- Show the learner each item in plain words: what happened, which file and section it points at, and the recommended change. Add your own view where you disagree, or where one change would fix several items.
- Never edit a prompt on the strength of an audit alone. Change it only after the learner approves, then make a new version of that prompt file (minor for behavior, patch for wording), keep the old one beside it, update the stable copy in voice-project/, and push to main.
- An item pointing at a single plan key (a wrong or unclear key) can be fixed in the next plan without asking, and named in the reply.
- Keep a short list of audit items the learner declined in the project memory, so the same suggestion is not raised again.

## 10. Practice exam misses

The learner's weekly practice exam (practice engine) finds what they do not know yet, the same job an entry quiz does. Its misses go to the voice coach for a teaching pass first, then to the tutor's next re-test. The practice engine stays standalone: never edit it, its ledger, or its debrief.

**When.** The session that grades the exam saves the form, key, results export, debrief, and ledger in the project folder practice/, then runs this section right away. The hourly brief check runs it for any debrief whose form is not in the newest plan's record.exams. Nothing is needed from the learner.

**Build the exam handoff** from the debrief and the ledger's consolidated miss table:

- One entry for every incorrect item and every correct item tagged guessed or narrowed. Never leave out a correct answer they flagged as unsure: it still needs a teaching pass. Only known and untagged correct answers are not entries. One entry per leaf: merge several misses on the same leaf.
- Fields as in the tutor's handoff: id, term (objective list spelling), obj, kind, route, key, said, misconception, teach, plus source "exam-f<N>" and tag (known, narrowed, guessed, or untagged).
- kind: "reteach" when the tutor ledger has the leaf at TAUGHT or above or a non-null last_taught_session, or the voice evidence has a taught entry for it. Otherwise "first_pass".
- route: "page" for subnetting math, command output, or anything that needs a diagram. Everything else "voice".
- said: the option text they picked, or "guessed right" for any correct answer tagged guessed or narrowed (tag keeps which).
- misconception: for a confident error (wrong, tagged known), the debrief's condition under which their answer would be right. Otherwise the debrief's note on what their answer describes, in a few words.
- teach: three to five spoken sentences from the debrief's key rationale and discriminator, concrete first, no symbols. Never mention the exam in it.
- File: practice/<code>-f<N>-handoff.json, `{ "handoff_version": "1.0.0", "cert": "...", "source": "exam-f<N>", "exam_form": N, "date": "<date sat>", "after_tutor_session": <newest tutor session_count>, "after_voice_session": <highest voice session with a brief>, "entries": [ ... ] }`.

**Then:** add the form to record.exams, rebuild the plan under section 4 (in place if the newest plan is unused), mirror the plan and copy the exam files to state/practice/ in the repo (section 7), and refresh the next tutor session bundle so it carries the exam handoff file. The nightly drill update adds the exam's wrong answers to the drill page bank, so this section leaves the bank alone.

**Reply to the learner** in two or three lines: how many exam entries went to voice and how many to the page. Never tell them what the next voice session starts with.

## 11. Session labels and the session map

The learner counts study sessions by the voice plan number. Each study session is three steps, and these are the only names they see: "Session N opening quiz" (the tutor entry test whose misses build plan N), "Session N voice teach" (voice session N on plan N), and "Session N closing test" (the tutor closing test after voice session N taught the arc). Internal numbers never change: tutor ledgers, reports, handoffs, bundles, plans, and briefs keep their own numbers and file names.

**The map.** drill/voice/session-map.json (repo copy: state/session-map.json) links each label to the internal numbers. After every run, update it:

- A tutor entry test handoff: set that session's opening_quiz to the tutor session number, with N = the plan it builds or rebuilds.
- A tutor closing test: set closing_test for N = the highest whole voice session that taught the arc.
- A voice brief: add its session (4.5 included) to voice for the plan's session.
- When a next tutor bundle is written, set the step it will run to its tutor number with status "next".

**Labels in what the learner sees.** Name steps by label in replies, such as "Session 6 voice teach is ready." Begin each tutor session bundle's first line with its label, such as "Session 6 closing test." The tutor prompt uses that label in its test's subject line.

## 12. The quiz page

The learner takes opening quizzes and closing tests on the Net+ Quiz page (tutor prompt section 14, QUIZ PAGE MODE). The page reads quiz/current.json and the quiz files from the project folder quiz/, and their answers and submissions live in the page's database.

- **After every run of this spec** that rebuilt a plan (a brief, a tutor handoff, or a practice exam), run the tutor prompt's build step with the current Kurt tutor prompt, so the next quiz reflects what the voice coach just taught. Never replace a quiz the learner has already started answering (the page's db doc answers/<id> exists).
- **The opening quiz follows the closing quiz.** As soon as a session's closing test is graded, build the next opening quiz (entry test) and point the page at it, whatever review entries remain in the plan's teach list. The learner wants new material every day; open teach entries are review and ride along in the plan. The new quiz's misses go in teach ahead of the review entries, as section 4 orders them. Tell the learner in one line when it is on the Opening quiz tab.
- **A quiz grade** writes the tutor handoff file, so it triggers the normal "after a tutor session" run of this spec, then the next build.
- **"Kurt is ready."** Once the plan is mirrored to the repo after a quiz grade, set the page's db doc status/<id> to `{ "graded": true, "kurt_ready": true, "plan": N, "at": "<ISO UTC>" }`. The page shows that line, so the learner knows they can start the voice chat.
- Copy quiz/ results and current.json to the repo under state/quiz/ in the same commit as the plan.
- The chat bundle (tutor/session-N/) is still written for every next tutor session, as the fallback.
