# Challenge brief: Meeting Chaos

## The problem

A team had a ten-message email thread about a launch. Nobody wrote anything down properly.
Your job: make Claude turn that thread into three things, reliably:

1. **A decision log**: what was decided, and what was replaced.
2. **Action items**: who does what, by when. Where nobody owns it, say so.
3. **A follow-up message**: short, ready to send, asking people to confirm what is open.

The thread has traps. Some of them will catch a plain "summarize this" request.

## Time: 35 minutes

| Minutes | What |
|---|---|
| 0–5 | Set up the Project, run a baseline |
| 5–20 | Improve the instructions and re-run |
| Halfway | The facilitator posts a second, hidden thread. Run it without changing your instructions |
| Last 5 | Prepare your two-minute story |

## Steps

1. **Create a Claude Project.** Name it after your team. Open Project instructions.
2. **Baseline.** Use this as your first instruction: `Summarize this meeting thread.`
   Paste [thread-1](thread-1.md) into a new chat in the Project. Do not improve anything yet.
3. **Score it** with [answer-key-1](answer-key-1.md). One point per check. Write the score down.
4. **Change one thing** in the instructions. Run the thread again in a new chat. Score again.
5. **Repeat.** Post your score in the Teams chat after each run:
   `Team name · checks passed · what you changed`.
6. **When the second thread arrives,** run it with your current instructions. Do not edit them first.
   Score it. Then you may improve and run again.

## Roles

- **Driver**: shares the screen and types in Claude.
- **Tester**: scores each run against the key and keeps the scorecard.
- **Presenter**: tells your story at the end.

In teams of four, two people can share the tester role.

## Ideas if you get stuck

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

## Show and tell (2 minutes per team)

1. Your score, and what you changed first.
2. The change that moved the number most.
3. One thing that surprised you.
