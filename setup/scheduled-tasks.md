# Scheduled tasks

Create both from the Study desk thread, in the learner's time zone.

## 1. Hourly study check

- **When:** hourly during the learner's hours, 7 AM to 10 PM unless they said otherwise, at an off-peak minute such as :07. On a Pro plan, offer every two or three hours instead: each run uses some of their plan, and Submit already wakes grading right away.
- **Where it runs:** it wakes the Study desk thread, not a new one, so only one thread ever grades, builds and pushes.
- **Prompt:**

```
Study check. Pull main of <OWNER/REPO> first, and look on any claude/ branch for a brief too. Use the newest prompts in the repo and follow CLAUDE.md. Do these in order.

1. Briefs. For each state/voice/briefs/drill-session-N-netplus-brief.md whose session is not in record.briefs of the newest drill/voice/drill-session-*-netplus.json, or whose entry there is marked interim and the brief is now final, run the voice builder in full, oldest first.

2. Grade. List the "submissions" collection in the Net+ Quiz page's database (artifact <QUIZ PAGE ID>). Grade any submission with no quiz/results/<id>-results.json under tutor section 14 (Grade), then run the builder sections 1 to 7, 11 and 12, and set status/<id>.

3. Practice exams. If a practice exam page has a results doc with no debrief in practice/, grade it under the practice engine. For any *-f<N>-debrief.md whose form is not in record.exams, run builder section 10.

4. Build what is due. A closing quiz is due when the newest opening quiz is graded, every leaf of it that did not verify has a voice "taught" entry since, and no quiz exists yet for the next tutor session number. The next opening quiz is due as soon as the closing quiz is graded, whatever review is still open. If every leaf of an opening quiz verified, go straight to the next opening quiz. Build under tutor section 14 (Build), never reuse a practice exam scenario, and never replace a quiz that has been started (db doc answers/<id> exists).

5. PBQ topics. If anything was graded, or the newest ledger is newer than pbq/topics.json, rewrite its leaves from the ledger: every leaf at TAUGHT, IN PROGRESS, VERIFIED or MASTERED as {id, name, obj, state}, plus objective_titles and updated_at. Keep the learner field.

Mirror to the repo and push to main. Then send one short reply: what was right and missed, which quiz is ready on which tab, and any audit items as suggestions to approve. If nothing was new, change nothing and say nothing.
```

## 2. Nightly drill update

- **When:** once a night, outside the learner's hours.
- **Where it runs:** a new thread each time.
- **Prompt:**

```
Nightly update of the Net+ Quick drill question bank, /mnt/project-files/drill/missed-bank.json. Work silently, and message the learner only if something is broken. Follow CLAUDE.md.

1. Read the bank, its how_to_update field, and drill/bank-sync-state.json, which lists the sources already processed. Create that file if it is missing.
2. Find new misses since the last run in quiz/results/, the tutor reports and handoffs in tutor/, and the practice exam debriefs in practice/. Voice results are added by the voice builder, so skip them.
3. Add each new miss to the topic it belongs to and set that topic's status to missed. For a new concept, add a topic with key, explain, and 3 or 4 multiple choice questions. Never delete topics or misses, and keep ids stable.
4. Check every fact and answer you write against the objectives file and, where it could have changed, a web search.
5. Confirm the file is valid JSON, set updated to today's date, save, and re-read it. Record what you processed in drill/bank-sync-state.json. Pull, copy the bank to state/missed-bank.json in the repo, and push to main.

If nothing is new, change nothing.
```
