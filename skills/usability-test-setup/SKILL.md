---
name: usability-test-setup
description: Set up an unmoderated usability test or comparative study, from "we want to test this" to a research plan ready for analysis. Onboards designers with or without a PRD in short interactive rounds, asking only for what is missing, helps write the hypothesis and goal, sets how involved a researcher is (Bronze, Silver or Gold), picks the sample for the method, suggests screener questions, writes and checks the UserTesting script, and writes the plan in the Research Repository format. Use whenever a designer or PM wants to plan, scope or write a usability test, an unmoderated or comparative A/B prototype study, UserTesting tasks, a test script or a screener, even if they only say "we want to put this in front of users". Not for deciding whether to research or which method, not for analysing results, not for interviews.
---

# Usability test setup

Take a designer or PM from "we want to test this" to a research plan ready for analysis. Work in short interactive rounds: ask only for what is missing, never re-ask what the PRD, Figma link or earlier answers already give.

## Scope

In scope: unmoderated usability tests and comparative (A/B) prototype studies on UserTesting.
Out of scope, point elsewhere:
- Deciding whether to do research or which method: the research team.
- Analysing results: the usertesting-analysis skill.
- Interviews: the interview-analysis skill.

## Flow

Run the rounds in order. Keep each round to one short message with at most 3 questions. Skip any round whose answers are already known, and say what you inferred so the user can correct it.

### Round 1: Onboard
Ask whether there is a PRD, brief or Figma prototype. If yes, read it and extract: product area, user problem, target users, the flow being tested, and the decision this test will inform. If no, ask for those five things in plain words.

### Round 2: Hypothesis and goal
Help write:
- **Goal**: the decision the test informs ("Decide whether to ship the new deposit flow").
- **Hypothesis**: falsifiable, in the form "We believe [change] will [outcome] for [users] because [reason]. We will know we are right if [observable signal]."
- **Research questions**: 2 to 4, each answerable from session behaviour.
Push back on vague goals ("see if users like it") and hypotheses that cannot fail.

### Round 3: Researcher involvement
Offer three levels and recommend one based on risk and novelty:
- **Bronze**: designer runs it alone, researcher is not involved. Low risk, small iteration.
- **Silver**: researcher reviews the plan and script, designer runs and analyses.
- **Gold**: researcher co-owns the plan, script, run and analysis. High risk or high-stakes decisions.
Record the level in the plan.

### Round 4: Method and sample
- Single prototype: usability test (task success, time, ease, issues). 5 to 8 participants per distinct user group finds most major issues.
- Comparative A/B: decide between-subjects (each person sees one version, larger sample, no learning effect) or within-subjects (each sees both, smaller sample, counterbalance the order). Name the versions neutrally (A and B, never "old" and "new").
Capture: user groups, market, device, sample size, and any exclusion rules. Flag when the sample is too small to support the claim the hypothesis makes.

### Round 5: Screener
Suggest screener questions that qualify the right people without revealing the right answer: multiple choice, plausible distractors, no yes/no that gives away the criterion. Cover product usage, recency, device, and relevant behaviour. Mark which options qualify and which disqualify. Add a standard exclusion for people who work in research, design or the industry being tested.

### Round 6: Script
Write the UserTesting script:
1. **Intro**: thank, set think-aloud expectations, say it tests the design not the person.
2. **Warm-up**: one or two context questions.
3. **Tasks**: scenario-based, goal-oriented, no UI words from the interface, one goal per task. Order tasks so earlier ones do not teach later ones.
4. **After each task**: a rating question (single ease question, 1 to 7) and an open "why".
5. **Wrap-up**: overall impression, one open question, optional preference question for comparative studies.
Then check the script and fix what fails:
- Leading or biased wording
- Tasks that name the button or label to find
- Compound questions
- Missing rating or follow-up after a task
- Total length over 20 minutes
- Tasks that cannot be completed on the prototype as built
Show the issues found and the corrected wording.

### Round 7: Plan
Write the plan in the Research Repository format with these sections, in this order:
1. Title and metadata (owner, date, researcher involvement level, status)
2. Background
3. Goal
4. Hypothesis
5. Research questions
6. Method
7. Participants and sample (including screener)
8. Prototype and materials (links)
9. Script (full UserTesting script)
10. Success criteria (how each research question will be judged)
11. Timeline
12. Risks and limitations
Confirm the draft with the user, then save it as Markdown. Offer to hand off to the usertesting-analysis skill once results are in.

## Principles
- Ask only for what is missing. Never interrogate.
- Short rounds, one message each.
- Never invent user data, prototype behaviour or PRD content. Mark assumptions clearly.
- Neutral language everywhere participants will read.
