---
name: settle-what-good-looks-like
description: Finds where the people you interviewed disagree about the right answer, and helps settle it with real examples before anyone writes code. Use when turning stakeholder notes, a transcript or a brief into something to build, especially when two people want different outcomes, a rule has unofficial exceptions, or "it depends who you ask". Leaves a list of what is agreed, a short session to settle the rest, test cases and a pass mark for launch. Not for preparing interview questions or summarising meetings.
---

# Settle what good looks like

When two experts disagree and you pick a number so you can keep coding, you have taken a side. The software then enforces it, and nobody decided it.

Your job is to find those spots, keep them out of the code, and get them settled by the people who own them.

## 1. Sort what you heard

Go through the notes and put each rule, number and opinion in one group:

| Group | How to tell | What to do |
|---|---|---|
| **Agreed** | Everyone it affects said the same, one clear owner decided it, or it was said in front of the others and nobody objected | Build it. Don't reopen it. |
| **Fact to check** | A record or a stopwatch could settle it: how often, how long, how much | Name the record and who has it. Never negotiate a fact. |
| **Not agreed** | People want different answers, or official policy and real practice differ | Settle it with step 2. |
| **Only one side heard** | Someone reported what another person thinks | Ask that person. Until then, treat it as not agreed. |

Quote the words behind each entry. An estimate ("three hours, maybe more", "a few a month") is a fact to check, even when nobody disputes it. Don't use it as a target or baseline until it has been checked.

**If nothing is in "not agreed" or "only one side heard", say so in one line, skip step 2 and go on.** Don't invent a disagreement or suggest a meeting to look thorough.

## 2. Settle it with real examples

People argue about principles and agree about cases. Plan a short session with the people who disagree and about five real cases from their own records:

- one ordinary case
- the case they argued about
- one where being wrong in one direction hurts
- one where being wrong in the other direction hurts
- one odd case that breaks the usual rule

Name actual cases where the notes give them. Otherwise say exactly what to look for and where. Never make up a case and present it as real.

For each case:

1. Show both people the same facts, including what each choice costs.
2. Each writes down an answer and a reason **before** they talk, so the loudest person doesn't decide.
3. Compare. Where answers differ, ask what fact would change their mind.
4. Record the agreed answer and the reason. The reasons become the rule.

**If they still disagree,** the case stays marked UNANSWERED. Agree beforehand on one named person who decides, and by when. That person is never you.

Give the user the session as something they can run: who, how long, the cases, a blank answer table and a message inviting people to it.

## 3. Keep the gap out of the code

Until it's settled:

- **No default.** Don't use either side's answer, or a midpoint, as a setting, placeholder, example value or starting guess. "Editable" doesn't help: people keep the default.
- Make the missing answer visible. The setting is required and empty, and the program says "not decided: ask <name>".
- Say what can be built now without it, and start there. There is nearly always something.
- **Flag what looks unusual and ask.** If one customer, amount or event is far outside the normal pattern, show why and ask a person before recommending anything for that item. You may choose the cut-off for *asking*: label it as your starting guess and tune it on past data. A question costs a moment, so don't hold the flag back because nobody agreed the cut-off. The *answer* is still theirs.
- Anything someone called a disaster becomes a rule the software must never break, with a test.

## 4. Turn answers into tests

One row per case, using the numbers from the notes:

| Case | Input | Expected | Agreed by |
|---|---|---|---|
| *an agreed case* | *real values* | *the answer* | *names or roles* |
| *a disputed case* | *real values* | **UNANSWERED** | *who decides* |

Never fill in an UNANSWERED row yourself, and mark any input you made up. In code, write it as a skipped test that names who decides.

## 5. Agree the pass mark before building

Skip this if nothing in the build uses AI or judgement: ordinary tests are enough.

One accuracy figure hides which mistakes were made. Split "95% accurate" into a row for each kind of mistake:

| What could go wrong | What it costs | Pass mark | Agreed by |
|---|---|---|---|
| Misses a real one | *from the notes* | *proposed* | *who* |
| Raises a false alarm | | | |
| Gives a wrong detail | | | |
| Guesses when it should ask | | | |

- **The people who live with the mistakes set the numbers.** Offer a starting figure if it helps, marked "proposed, not agreed".
- **Real past cases, answered by someone who does the work.** 20–50 is a fair start. Include plenty where the right answer is "nothing to do", and some where it is "ask".
- **Keep a set aside.** Don't look at it while building. If you change the build because of what it shows, you need fresh cases to test again.
- **Score the way it's done today** on the same cases, so there's something to compare with.
- **Run every case at least three times.** The same input can get a different answer. Every run has to pass.
- **Read each failure** before changing anything. Sometimes the expected answer is what's wrong.
- **Agree what happens next, before seeing a score:** pass, and it runs beside the person for an agreed time while they still do the work their way. Fall short, and it doesn't launch, or it launches only for the cases it handles, with a person checking. Say who decides.
- **After launch,** a person checks a sample on a set day, and every mistake becomes a new test.

A small set can't prove that a mistake never happens. Say how many cases the result rests on.

## 6. Say how the money comes back

Write the sum with blanks where nobody has measured yet:

> (time saved × what that time costs) + (mistakes avoided × what one costs) − (cost to build and run)

Work it out over one year, and turn weekly or monthly figures into yearly ones first. Keep one-off build cost separate from yearly running cost. For each blank, say who can fill it. Use only figures from the notes, and label unchecked ones. If the sum can't be done yet, say what to measure first. If a cheaper fix does the job, such as correcting a setting, say so before proposing a build.

## Protect the people who talked to you

If someone shared something in confidence, raise the **question** without the **source**. "How should we handle requests just after the deadline?" can go to the group. "Sam already breaks this rule" can't. Mark anything in your output that mustn't be forwarded, and tell the user when a confidence and the decision can't both be kept, so they can speak to that person first.

## What to leave behind

Keep it short enough to act on today, in this order:

1. **Decision:** what to build now, and what waits on whom
2. **Sorted list** from step 1
3. **Session plan**, only if something needs settling
4. **First version:** inputs, rules, output, and what it must never do
5. **Tests and the pass mark**
6. **The sum**
7. **Next step:** one action

If asked to start building, build the agreed part.
