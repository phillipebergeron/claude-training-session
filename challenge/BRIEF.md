# Challenge brief: Meeting Chaos

## The problem

A project team had a ten-message email thread about a launch. Nobody wrote anything down properly.
Your job: make Claude turn that thread into three things, reliably:

1. **A decision log**: what was decided, and what was replaced.
2. **Action items**: who does what, by when. Where nobody owns it, say so.
3. **A follow-up message**: short, ready to send, asking people to confirm what is open.

The thread has traps. Some of them will catch a plain "summarize this" request.

## How it works: solo, in your own Claude

You work alone, in your own Claude account, while everyone else works on the same task.
There are no breakout rooms. Stay in the main Teams meeting, keep your microphone muted
and use the meeting chat to ask for help, share scores and help others.

**Pick Haiku as your model** (the model picker is in the chat box). Haiku is the smaller, faster model.
With a vague request it fails checks, such as skipping the follow-up message or naming
an owner nobody named. With clear instructions it passes them. That makes it easy to see
what each change you make does to your score.

## Time: 35 minutes

| Minutes | What |
|---|---|
| 0–5 | Set up your instructions, run a baseline |
| 5–20 | Improve the instructions and re-run |
| Halfway | The facilitator posts a second, hidden thread. Run it without changing your instructions |
| Last 5 | Pick your story: what you changed and what surprised you |

## Steps

1. **Set up a place for your instructions.** The simplest way works in every version of Claude: open a new chat and paste your instructions at the top of the first message, above the thread. Keep your current instructions in a note, so you can paste them again for each run.
   If you prefer a Project, create a classic one: click **+ New Project**, and if you see **Project coordinator**, turn it off. Then click **Set project instructions**. Every new chat in the Project will use them.
2. **Baseline.** Use this as your first instruction: `Summarize this meeting thread.`
   Paste [thread-1](thread-1.md) into a new chat (inside the Project, if you made one). Do not improve anything yet.
3. **Score it** with [answer-key-1](answer-key-1.md). One point per check. Write the score down.
4. **Change one thing** in the instructions. Run the thread again in a new chat. Score again.
5. **Repeat.** Post your score in the Teams chat after each run:
   `Your name · run number · checks passed · what you changed`.
6. **When the second thread arrives,** run it with your current instructions. Do not edit them first.
   Score it. Then you may improve and run again.

## Your loop

**Write** the instruction → **Run** it on the thread in a new chat → **Score** it with the key → **Change one thing**.
You are driver, tester and presenter in one, so keep the scorecard open next to Claude.

## Ideas if you get stuck

The facilitator will also post hints in the chat at set times. Try these first:

- Give Claude the exact format you want, with section headings.
- Tell it what to do when information is missing or two messages disagree.
- Split the job: one chat to find decisions and conflicts, a second to write the follow-up.
- Ask Claude to critique your instructions: "Here are my instructions and the answer I got. What is unclear?"
- Add one short example of a good output to the instructions.

## Rules

- Use only your Claude account. No code, no extra tools needed.
- One change at a time, so you know what moved the score.
- A change you can explain beats a change you cannot.
- Most points wins. Points on the hidden thread count.

## Show and tell (2 minutes, a few volunteers)

Everyone posts a one-line summary in the chat. A few volunteers, picked for the biggest jump or the best surprise, tell their story live.

1. Your score, and what you changed first.
2. The change that moved the number most.
3. One thing that surprised you.
