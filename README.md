# Kurt cert study kit

A study setup for any IT certification that runs inside Claude. You tell it which cert and give it the official exam objectives, and it does the rest. You take short quizzes on a page, a tutor named Kurt teaches you what you missed by voice, and a second quiz checks that it stuck. Everything you get wrong is tracked, so nothing slips and you don't re-study what you already know.

This page has two parts: **[For you](#for-you)** and **[For your Claude](#for-your-claude)**.

---

# For you

## How it works

You end up with two Claude projects that talk to each other through your own private copy of this GitHub repo.

| Where | What happens there |
|---|---|
| **Study project** (the new style project, with threads) | Builds and grades your quizzes, keeps your record, builds practice exams, plans what Kurt teaches next. Your quiz page lives here. |
| **Kurt voice project** (a regular chat project) | Where you talk to Kurt out loud. He reads the plan, teaches it, drills you, and saves a report when you say "done." |
| **Your private GitHub repo** | The mailbox between them. Plans go one way, Kurt's reports come back the other way. You never need to open it. |

```
 Opening quiz  ->  graded  ->  Kurt teaches your misses by voice  ->  Closing quiz  ->  next Opening quiz
 (quiz page)                   (voice project)                        (quiz page)
```

**Your routine, once it's running:**

1. Take the **opening quiz** on your quiz page. It's new material, so "don't know" is a fine answer. Press Submit.
2. Wait for the page to say **Kurt is ready**.
3. Open a new chat in the Kurt voice project and type `go`. He tells you to start voice. Start it and say anything.
4. Talk it through. Interrupt, argue, ask why. Say **"done"** whenever you want to stop, even after two questions. He saves his report.
5. Take the **closing quiz** when it shows up on the page. Claude looks for Kurt's report about once an hour. If you don't want to wait, tell the Study desk thread "Kurt's done." The closing quiz checks what he just taught plus older topics.
6. The next opening quiz follows. Do as many or as few rounds as you like.

**Whenever you want:** the **Quick drill** tab asks multiple choice questions on what you've missed. It starts empty and fills up as you study. The **PBQ drill** tab writes you a fresh performance-based question on things you've already studied.

**About once a week:** tell the study project "build me a practice exam." You get a full timed form, and your misses go to the top of Kurt's list.

## What you need

- **A paid Claude plan with the new Projects.** Projects are in beta on Pro, Max, Team and Enterprise. Look for **Projects** in the sidebar at [claude.ai/code](https://claude.ai/code). If it isn't there, [join the waitlist](https://claude.com/form/projects). This setup runs scheduled checks, so it uses more of your plan than ordinary chatting, most noticeably on Pro.
- **A free GitHub account.** Kurt saves his reports there, so the setup doesn't work properly without one.
- **The official exam objectives for your cert**, usually a free PDF on the vendor's site. Some vendors call it an exam guide, a blueprint, or a skills outline. Make sure it matches the exact exam code you're taking. It isn't included here because vendors generally don't allow copies to be passed around.
- **The Claude app on your phone**, for voice.

## Setting it up

### 1. Make your own private copy of this repo

Sign in to GitHub and open the [import page](https://github.com/new/import).

1. For the source URL, paste `https://github.com/JoelScharenberg/kurt-netplus-study-kit`. It's public, so leave the username and password boxes empty.
2. Name it anything, such as `cert-study`.
3. Choose **Private**. It will hold your scores and answers.
4. Click **Begin import** and wait a minute for it to finish.

Don't use the Fork button. A fork of a public repo can't be made private.

### 2. Connect GitHub to Claude

Go to [claude.ai/connect-github](https://claude.ai/connect-github), sign in, and install the Claude GitHub App on your new repo.

### 3. Create the study project

At [claude.ai/code](https://claude.ai/code), open **Projects** and click **New project**. Name it after your cert, add your new repo under **Context**, and leave **Project coordinator** on if you see that switch.

Then attach the objectives to your first message, fill in the first line, and paste this:

```
I'm studying for: [CERT NAME AND EXAM CODE]

Set up my certification study project. Everything you need is in the GitHub
repo attached to this project, which is my own private copy of the Kurt cert
study kit. The file attached here is the official exam objectives.

Start one thread named "Study desk", give it the file, and have it read
README.md and then follow SETUP.md in the repo from top to bottom. Keep that
thread open afterward, because it grades my quizzes from then on.

You have my go-ahead for all of this: commit and push straight to the main
branch of that repo, now and every time after, since it's only storage for this
project. Publish my own private copy of the quiz page. Create the two scheduled
tasks described in SETUP.md.

Ask me only the questions SETUP.md lists, all in one message. When you're done,
give me the link to my quiz page and the exact text to paste into my Kurt voice
project.
```

That's the only upload. Claude turns it into the file everything else reads and puts it where both projects can find it.

### 4. Create the Kurt voice project

1. In the regular Claude chat at [claude.ai/projects](https://claude.ai/projects), create a second project called "Kurt". If you see a **Project coordinator** switch, turn it **off** for this one. Keep the project private.
2. In its project knowledge, click **+**, choose **GitHub**, pick your repo, and select the whole **voice-project** folder. Do this after step 3 has finished, so your objectives are in it.
3. Paste the text your study project gave you into this project's instructions.

### 5. Check that Kurt can save

After your first opening quiz, do a short voice chat and say "done." You want to hear **"Saved."** If he shows you a report instead, copy it into the Study desk thread. That works every time, it's just one extra step.

## If something seems off

| What you see | What to do |
|---|---|
| Kurt is teaching old material | Say or type "update from GitHub" before you start voice. If your project shows **Sync now** on the repo, press it. |
| Kurt didn't save | Type `brief` and paste what he gives you into the Study desk thread. |
| The quiz page says grading didn't start | Press **Start grading now**. If that fails, the hourly check picks it up. |
| A quiz verdict or something Kurt said is wrong | Tell him, or say "note that." It gets reported to you as a suggested fix, and nothing changes until you say yes. |
| You passed and want to study for another cert | Make a fresh copy of this repo and set it up again. Each copy is for one cert. |
| You want something to work differently | Tell the Study desk thread. It's your copy, so change whatever you like. |

---

# For your Claude

**If you were asked to set this up,** read this section, then follow [SETUP.md](SETUP.md) from top to bottom. **If it is already set up,** [CLAUDE.md](CLAUDE.md) holds the standing rules and the map of which file runs what.

## The parts

| Part | File | Job |
|---|---|---|
| Tutor, Kurt edition | `tutor/tutor-prompt-v1_30_0-kurt.md` | The testing brain. Decides what is tested, scores strictly, keeps the ledger, and is the only thing that can mark an item verified or mastered. Section 14 covers building and grading for the quiz page. |
| Voice builder | `voice/voice-drill-builder-v1_12_0.md` | Runs between sessions in the study project. Turns quiz and exam misses into Kurt's next plan, and turns Kurt's brief into record updates. |
| Voice coach, Kurt edition | `voice/voice-drill-prompt-v2_13_0-kurt.md` | Runs live in the voice project. Teaches the plan, drills, writes the brief. Never writes state. |
| Practice exam engine | `practice-engine/universal-practice-engine-v1_5_1.md` | Builds and grades full practice exams. Standalone, and not in Kurt's voice on purpose. |
| Quiz page | `quiz-page/index.html` | The quiz page artifact: Opening quiz, Closing quiz, Quick drill, PBQ drill. |
| Voice project folder | `voice-project/` | What the voice project reads, under file names that never change. |
| State | `state/` | Empty starting state. `study.json` says which cert this copy is for. Becomes the history of the study record. |
| Schedules | `setup/scheduled-tasks.md` | The two scheduled task prompts. |

## How data moves

1. The learner submits a quiz. The page saves it in its own database and wakes the thread that published it.
2. That thread grades under tutor section 14 and writes the ledger, report, handoff file and results.
3. The builder turns the handoff into plan N and pushes it to `voice-project/current-plan.json` on main.
4. Kurt reads that plan from main, teaches it, and saves `state/voice/briefs/drill-session-N-brief.md`.
5. The hourly check finds the brief, runs the builder, and builds the closing quiz once every miss from the opening quiz has been taught.
6. A graded closing quiz leads straight to the next opening quiz.

The working copies of all study state are in the project's shared files (`/mnt/project-files/`). The repo is the mirror and the only path to and from the voice project.

---

This kit is not affiliated with or endorsed by any certification vendor. Its questions are original and are not real exam questions.
