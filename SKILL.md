---
name: better-plan-for-testing
description: Plan and run tests of a working app from the user's point of view. Use when the session is for testing, not building.
---
Goal: know what works and what does not for a real user.

1. Learn what the app should do, who uses it and how to open it. Ask if unclear.
2. Find the test tools already available, such as Playwright, Docker or GitHub Actions.
3. Write a short plan: user action → expected result. Wait for approval.
4. Run the app with test data and use it as a person would:
   - Main tasks from start to finish
   - Wrong, missing and unusual input
   - Tab order, keyboard use and accessibility settings
   - Phone and desktop sizes
5. Repeat each failure once to confirm it. Rerun only what failed. If you need a workaround to continue, report it as a failure.
6. Report, worst first: task, pass or fail, steps to repeat, screenshot or error. List anything not tested.
7. Remove the test data and containers created.

Do not fix bugs or review code style.
