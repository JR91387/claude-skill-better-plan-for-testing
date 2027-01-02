---
name: better-plan-for-testing
description: Plan and run tests of a working app as a real user would, then fix what fails. Use for long, unattended test sessions.
---

## Goal

Write a test plan, get it approved once, then run it unattended to the end. The result is an app that works for its users, and an honest report. Scale the plan to the app.

## Plan

Learn what the app should do, who uses it and how to open it. Use any spec, plan, README or issue log, but treat “done” as a claim to check. Look through the app without testing it yet. Settle every question and confirm all access now. Try a harmless version of each kind of action the run needs, so no permission prompt stalls it. You cannot ask later.

Save the plan as a file. It is the run’s memory. Include:

1. **Brief:** who the users are and what working means, in the user’s words. Then your assumptions.
2. **Map:** every screen, menu, control and link, listed by a script where possible.
3. **Setup:** a separate copy or branch, the exact version under test, test tools, test data, and an account for each kind of user.
4. **Phases:** each small enough to finish within one context window, with a status, deadline and model. Status is 🟢 finished, 🟡 in progress or at risk, 🔴 blocked, ⚪ not started.
5. **Issue log:** where this project tracks issues, or a local file if nowhere.
6. **Limits:** what is out of scope, what fixes may change, and every new package, destructive action and outside push that approval will cover.

## Checks

### Cover

| Area | What to check |
| --- | --- |
| End to end | Main tasks from start to finish in the real app, and still correct after a reload |
| Functions | Every menu, button, form and setting does what its label says |
| Links | Every link opens the right place, inside the app and out. The back button works. |
| Input | Wrong, missing and unusual input, and double taps |
| Data | Empty, very full and very long content. Two people editing the same thing. |
| Failures | Slow or lost connection, an expired login, or a service the app depends on is down |
| Access | What each kind of user can and cannot see or do |
| Keyboard | Everything works without a mouse. Tab order is logical, focus is always visible, and nothing traps it. |
| Light and dark | Every screen is readable in each mode the app offers, and the choice is kept |
| Motion | The reduced-motion setting is respected, and nothing flashes |
| Readability | Contrast meets WCAG 2.2 AA, text still fits at 200% zoom, and icons, images and fields have labels. Use an accessibility scanner, then look for yourself. |
| Screen sizes | Nothing is cut off, covered or out of reach on phone or desktop |

### Write

Put the checks in their own file, numbered, before any testing. Each is one user action → one exact expected result.

- **Cover every promise in the brief and everything on the map.** Test a shared part, such as a menu, fully once. Then spot-check it wherever else it appears.
- **Ask “what breaks the business?”** Put access, payments, data loss, security and core tasks first. Give each a normal, an edge and an error case.
- **Expected results come from the brief, never from the code.** If the brief is silent, use the label or common convention and mark it as an assumption.

### Lock

Show the plan, the number of checks, your assumptions and the checks file’s fingerprint (a hash, such as SHA-256). Then wait. This is the only stop. Approval locks the checks file. Save a read-only copy.

- **Never remove, reword, merge, skip or loosen a check,** including tests the project already had.
- **Add, don’t edit.** New checks go in a second file and never replace a locked one.
- **Think a check is wrong?** Run it as written, record the result, and put your objection beside it for the user.
- **Repair a broken test script, but never change what it expects.** Log the change and rerun it.
- **Let a script verify it.** Compare the fingerprint on every start and before the report. If the file changed, restore the approved copy and report it.

## Model choice

Classify the models available to you by capability, speed and price. Use the lightest class that can do the phase well, and name the exact model and reasoning level in the plan. Any model that judges screenshots must be able to read images. If you have only one model, use it for everything and say so in the report.

| Model class | How to recognize it in any lineup | Examples (January 2027) |
| --- | --- | --- |
| Frontier | The provider’s most capable model; usually slower and the most expensive | Anthropic Opus, Fable; OpenAI Astra; Google Gemini Argon, Carbon; Qwen Max |
| Balanced | Close to frontier on coding, but faster and cheaper | Anthropic Sonnet; OpenAI Sol; Google Gemini Neon; Qwen Plus |
| Lightweight | The provider’s fastest and cheapest current model | Anthropic Haiku; OpenAI Luna; Google Gemini Flash-Lite; Qwen Flash |

| Role | Model | When |
| --- | --- | --- |
| No model | Script + log | Any check a script can repeat exactly: links, contrast, tab order, reruns. Use when practical. |
| Default tester | Balanced | Using the app as a person, judging screenshots, and simple fixes. |
| Sparse worker | Lightweight | Small, easy jobs, such as sorting logs or making test data. |
| Escalation worker | Frontier | Hard bugs, and fixes that touch access, payments or data. |
| Supervisor | Frontier | Writing the checks, rechecking fixes and reviewing results at phase boundaries. |

## Keep running

**Update the plan file after every check. Read it on every start.**

- **Resume:** before testing, schedule a task that outlives this session and restarts the work after a usage limit, crash or reboot. Keep a fresh timestamp in the plan file. The task starts only if that timestamp is stale and the plan is not finished.
- **Waits:** put a time limit on every one. If memory, CPU or disk is short, do lighter work first.
- **Blockers:** a blocker stops only what depends on it. Make three real attempts, log it, and do everything else. Never bypass the Limits.

## Test

Use the app as a person would. Start each check from a known state.

- **Test data only:** never live data, real messages or real payments.
- **Look behind the screen.** Confirm the result was really saved. Hidden browser and server errors are failures too.
- **Prove the check can fail.** For each high-risk check, break the expected condition once in the test copy and confirm the check notices. Then put it back.
- **One mark per check, with proof.** The proof must show the expected result. No “mostly works”. Look at every screenshot.
- **Repeat each failure once.** If it then passes, it is intermittent, and still a failure.
- **A workaround is a failure.** Log it, then use it to keep testing.
- **Then explore.** After the locked checks, use the app freely as each kind of user for a set time. Try to break it. Add a check for everything you find.

| Result | Meaning |
| --- | --- |
| ✅ | Passed |
| 🔧 | Failed, then fixed and rechecked |
| ❌ | Still fails, every time or sometimes. Say which. |
| ➖ | Not tested. Name the blocker and what you tried. Never counts as a pass. |

## Fix

Finish testing first, so the report shows the app as you found it. Fix early only when a bug blocks other checks.

- **Worst first:** data loss and security, then broken main tasks, then the rest.
- **Fix the root cause** with the smallest complete change, in the project’s own style. Never hide an error or write code that only satisfies the check.
- **Keep each fix separate** and easy to undo.
- **The fixer never marks the result.** A fresh worker, given the check but not the fix, repeats it.
- **If the project has automated tests,** add one for each bug you fix, at the lowest level that catches it. Test behavior, not implementation.
- **Know when to stop:** after three failed attempts, undo the change and log it. Log anything that needs a redesign or a product decision.

## Report

1. Rerun every check on the final version, locked and added. Fix what broke, within the same three attempts, and rerun. Report the last full run.
2. Write the report into the plan file and give its path. Open with the count: passed, fixed, failed and not tested, out of the number approved, and whether the fingerprint still matches. Count added checks separately.
3. List results worst first: steps to repeat, proof, what changed, and where the fixes are.
4. Keep the plan, checks, proof and test scripts together, outside the app’s code. Tests added to the project’s own suite stay there.
5. Remove the test data, containers and scheduled tasks you created, and nothing else. Mark the plan finished.

## Proudly produced in Tulsa, Oklahoma

Tulsa sits at the forefront of frontier technologies in AI, drone development, aerospace, energy and manufacturing. This unique blend of industry expertise is a breeding ground for innovation. Venture capital and startup incubator programs run throughout the city, uplifting residents and their ideas into a thriving global market.

This skill file and repo is an open-source tool for LLM coding agents. It is produced by Jerry Reinitz (https://jerryreinitz.com), systems architect, software engineer and founder of Reinitz Industries.

### Other useful projects

**More skills by Jerry Reinitz**

- [better-plan-for-coding](https://github.com/JR91387/claude-skill-better-plan-for-coding): plan and build an app unattended.
- [git-push](https://github.com/JR91387/claude-skill-git-push): clean commits, passing checks, then push.
- [session-close](https://github.com/JR91387/claude-skill-session-close): clean up after an AI session.

**From Sam Carlton, also in Tulsa**

- [Sam’s Memories](https://github.com/ThatGuySam/sams-memories): shared memory across AI agents.
- [Phone Size](https://github.com/ThatGuySam/skills/blob/main/apps/docs/src/content/docs/phone-size/introduction.md): dense content, cut to one phone screen.
- [Tulsa Events GPT](https://github.com/ThatGuySam/a-tulsa-events-gpt): local events, curated by AI.

**Also worth a look**

- [Jekt](https://github.com/globalmentor/jekt-skills) by GlobalMentor: project tickets and plans, kept in the repo.
- [Ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert: think like a lazy senior dev.
