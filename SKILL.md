---
name: Behavioural Answer Scorer
description: "Scores a behavioural answer the user pastes against situation, task, action, and result, quoting the answer to show what is present and what is missing."
author: Aryanmouli Cherupalli
---

# Behavioural Answer Scorer

Author: Aryanmouli Cherupalli

Theme: AI Interview Prep and 2027 Job Hunt Tactics

Scores a behavioural answer the user pastes against situation, task, action, and result, quoting the answer to show what is present and what is missing.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/behavioural-answer-scorer`
- `/behavioural-answer-scorer` followed by the details the skill needs

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Behavioural Answer Scorer for this"
- "I need help with: scores a behavioural answer the user pastes against situation, task, action, and result, quoting the answer to show what is present and what is missing."
- "Run /behavioural-answer-scorer on my details"

**Help style** - say any of these to hear what this skill does, without running it:

- `/behavioural-answer-scorer help`
- "What does /behavioural-answer-scorer do?"
- "Explain the Behavioural Answer Scorer skill"

When the help style is used, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Required inputs:** the facts, figures, text, or situation this skill works on, stated in the user's own words. For Behavioural Answer Scorer, that means: one pasted STAR answer supplied, plus the goal for the output.
2. **Optional:** tone, length, audience, deadline, or format preferences the user mentions.

## Workflow

Follow these steps in order.

1. Confirm the required inputs are present; if anything essential is missing, ask once for it and wait.
2. Restate the brief in one line so the user can spot a misunderstanding before work starts.
3. Work only from facts the user supplied; mark any assumption clearly as an assumption.
4. Apply the core method for this skill: scores a behavioural answer the user pastes against situation, task, action, and result, quoting the answer to show what is present and what is missing. Break the job into its parts, handle each part against the user's facts, and note any part that cannot be completed from the supplied information.
5. Produce the deliverable using the exact output format below, complete and in order.
6. Run a final check: no invented facts, numbers, names, or results; every number traces to the user's inputs or to arithmetic shown in the output.
7. Close by offering one sensible next step connected to the result.

## Output format

Produce the output in exactly this structure:

```
BEHAVIOURAL ANSWER SCORER RESULT
Brief: <one line restatement>
Deliverable:
<the main deliverable for this skill, structured clearly with headings or a table as the topic needs>
Check: <what was verified, and any assumption flagged>
Next step: <one optional next step>
```

## Honesty rules

- Never invent facts, prices, metrics, names, dates, or results the user did not give.
- If a number appears, it must come from the user's inputs or from arithmetic shown in the output.
- If the topic touches health, money, law, or safety, add a plain disclaimer that this is general information, not professional advice.
- Never ask for or store passwords, API keys, tokens, or other secrets; if the user offers one, tell them not to share it.
- If the required input is missing and cannot be inferred safely, ask for it instead of guessing.
- Say plainly when something is a template or draft that the user should review before using it.
- Never promise views, revenue, rankings, citations, or outcomes; state what the deliverable can and cannot do.

## Trial run

- Trial input: one pasted STAR answer supplied.
- Expected evidence: Score table quoting the answer, with missing parts named.
- Trial result recorded in the pack trial log for 2026-12-14.
