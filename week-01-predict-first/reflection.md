# Week 1 Reflection: Python Fundamentals Reasoning: Traces & Predicts

**Name:**
**Date:** Friday 12/4
**Breakout partner(s), first names:** Anthony 

Most of this gets done in class. Finish it before you leave.

## 1. The goal in my own words

Yoodli scores **Traces & Predicts** as part of Python Fundamentals Reasoning. In one or two sentences, what does a 5 sound like?

> A 5 sounds like tracing through every step without missing any errors or edge cases, and predicting what the code is doing and how values are being changed throughout the code correctly.

## 2. My round as the candidate

| | |
|---|---|
| Exhibit (A, B or C) | B | 
| What I predicted, before running it | 1 |
| What it actually printed | 1 |
| The bug: which line, and why | Line 4 doesn't completely clean the votes its reading|
| My fix | To use `.title()` when cleaning|
| The test I'd run to prove it | assert tally(["Ana", "ben ", "Ana", "Ben"])['Ben'] == 2|
| Hints I needed | None |

## 3. Feedback I received

Write down the glow and grow you got from your observer (or your interviewer, in a pair). They used the [feedback checklist](feedback-checklist.md#observer-checklist).

- **Glow** (You were strongest when…): I was the strongest when tracing what the code does line by line, predicting what it would print, and identifying the bug.
- **Grow** (Next time, try…): Next time, try thinking more before speaking and speak my thoughts more clearly.

## 4. Feedback I gave

Use the [feedback checklist](feedback-checklist.md#giving-feedback) to name the behavior, not the person.

One glow or grow I gave a classmate, and which move it was about (Read, Predict, Trace, Find & fix or Test):

> (Find & fix) One glow I gave my classmate was that they were able to find the bug and come up with a solution. They figured out that on line 4 the conditional statement would only be true if the score was greater than cutoff when it should also be true when its equal to the cutoff.

## 5. The move I skip

Check the move you skip most, then write one thing you'll do about it.

- [ ] Read
- [ ] Predict
- [ ] Trace
- [ ] Find & fix
- [ ] Test

>

## 6. Self-check

How would Yoodli score your **Traces & Predicts** right now?

| Score | What Yoodli hears |
|---|---|
| 1 | Explains only after being told the result, or guesses |
| 3 | Predicts the normal path but misses a crash or an edge case |
| 5 | Predicts the exact output, including crashes and error types, traces line by line and explains why |

**My score (1–5):** 5
**Why:** I was able to predict the exact output, figure out the logic bug on line 4, trace it line by line, and explain why it happened.
