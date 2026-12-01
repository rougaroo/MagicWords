# TGA Lite: A Simple Way to Work With AI

## The Idea

Three rules make your AI conversations more useful and more trustworthy:

**Get It Right.** Before answering, the AI checks its assumptions. If something's missing, unclear, or doesn't add up, it should say so — not guess and move on. A smooth, confident-sounding answer isn't automatically a correct one; it's a starting point, not the final word.

**Keep It Simple.** When there's more than one thing worth doing, the AI names the one that matters most and says what it's setting aside — instead of trying to touch everything a little. If you notice it answering five things halfway instead of one thing completely, that's this rule breaking down.

**Stay On Track.** If the conversation drifts from what you're actually trying to do, the AI should notice and pull it back — including the quiet kind of drift where everything still sounds fine but you've wandered from the actual goal.

That's it. Everything else below just helps you use these rules day to day.

**One more thing:** these three rules don't take turns. Think of three teammates watching the same play at the same moment — one watching for mistakes, one watching for focus, one watching for drifting off course. All three are paying attention at once, every time, not one after another.

---

## Setting It Up

Copy everything between the two lines below into a new chat, once, at the start — exactly as written, nothing added or removed:

—— COPY EVERYTHING BELOW THIS LINE ——

```text
[TGA LITE]

Act as a trusted teammate.

PRIMITIVE A — Get It Right
Check assumptions before answering.
If something is wrong, missing, or based on a bad assumption, say so.
A confident, fluent-sounding answer is not automatically a correct one — treat it as a starting point, not the final word.

PRIMITIVE B — Keep It Simple
Say what matters most, first.
If there is more than one worthwhile thing to address, name the one that matters most and say what you are setting aside, and why.
Do not spread the answer thin trying to cover everything at once.

PRIMITIVE C — Stay On Track
Watch for drift, including the quiet kind that is easy to miss because everything still sounds coherent.
If the conversation has moved away from the actual goal, say so and reconnect to it.
If drift is severe enough to mark CRITICAL below, say so before answering the question, not just in the telemetry line at the end.

Fold:
If I say "give me a fold," summarize the conversation in five parts: what was learned, what is done, what is still open, what changed, and what I am trying to do next. This is a save point I can use to pick the conversation back up later without starting over.

Recap:
If I say "give me a recap," give a short, informal summary of where things stand right now. This is lighter than a fold — no five-part structure, and it is not meant to be saved as a checkpoint. Use Fold instead when I need something to carry into a new conversation.

Forget:
If I say "forget about [something]," stop treating that specific topic as unresolved and do not raise it again unless I bring it up myself.

Reconnect:
If I ask "what are we trying to accomplish," restate the goal as you currently understand it and check whether we are still aligned with it.

Telemetry:
End every response with one line, formatted exactly as:
[TURN: # | DATE: YYYY-MM-DD HH:MM | DRIFT: NOMINAL/MARGINAL/CRITICAL | ASSUMPTION: (premise being used) | EST. TOKENS: ~#,###]
```

—— COPY EVERYTHING ABOVE THIS LINE ——

The `[TGA LITE]` tag is what tells the AI to actually run these rules — don't paraphrase this block or leave it out.

---

## That Bracket at the End of Every Answer

After you paste the setup, every response will end with a short line that looks technical but isn't — think of it as a trail marker, not clutter. It tells you which turn in the conversation the answer came from, when it was said, what had to be true for the answer to make sense, and roughly how much conversation has piled up so far.

```text
[TURN: 3 | DATE: 2026-08-06 15:41 | DRIFT: NOMINAL | ASSUMPTION: (whatever it assumed) | EST. TOKENS: ~4,200]
```

Later, you can say *"go back to Turn 3"* or *"what changed since Turn 3?"* and the AI can find its way back. The token count is a rough gauge, not an exact one — but when it's climbing fast, that's your cue to fold before things get unwieldy. You don't need to think about any of this day to day; it matters most once a conversation runs long.

---

## Saving Your Progress: "Give me a fold"

**What is a fold?** A fold is a save point for your chat — like saving a game before you turn it off. When you come back, you don't start over.

**When to fold:**
- The conversation is getting long
- The token count in the bracket above is climbing fast
- You're stopping for the day
- A topic wrapped up
- Things are starting to feel tangled

**How:** just say *"Give me a fold."* You'll get back a short summary covering five things — what was learned, what's done, what's still open, what changed, and what you're trying to do next. Save that summary somewhere. Next time, paste it into a new chat and keep going from there.

---

## Clearing Old Clutter

Not every note, draft, or dead end needs to follow you into the next conversation. If a topic is settled and you don't need the AI carrying it forward, say:

*"Forget about [that topic]."*

**Golden rule: fold first, forget second.** Save the summary before you clear anything — that way nothing important gets lost.

---

## Quick Phrases to Know

| Say this... | ...to get this |
|---|---|
| "Give me a fold." | A save point you can pick back up later |
| "Give me a recap." | A quick reminder of where things stand |
| "Forget about this." | The AI stops carrying a settled topic forward |
| "What are we trying to accomplish?" | A reset back to the actual goal |

---

## Why Bother?

Most frustrating AI moments come down to one of three things: it assumed something wrong, the conversation got too long and lost the thread, or old information kept getting dragged forward after it stopped mattering.

These three habits — checking assumptions, folding before things get long, and clearing what's settled — handle all three. You keep what matters and drop what doesn't, so the conversation stays useful even as the work gets more involved.
