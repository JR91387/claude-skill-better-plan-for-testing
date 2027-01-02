<img alt="better-plan-for-testing: a robot finger tapping a phone screen" src=".github/brand/banner.jpg">

Approve one list of checks, then walk away. This skill tests your app the way a real person would, fixes what fails, and resumes after a usage limit, crash or reboot.

It covers full tasks, every menu and link, bad input, keyboard and tab order, light and dark modes, motion, readability, and phone and desktop sizes.

## How it runs

<img width="640" alt="Write the checks, you approve once, test everything, fix what fails, retest everything" src=".github/brand/how-it-runs.svg">

Once you approve the checks, they are locked. The agent can add checks, but not drop, reword or loosen one. A fingerprint shows if the list was changed.

## When a check fails

<img width="640" alt="For each failure: fix it, then ask if the check passes. If yes, mark it fixed. If it still fails after three tries, log it. Then loop back for the next failure. When none are left, you get an app that has been fully retested, plus a report." src=".github/brand/when-a-check-fails.svg">

The report counts what passed, was fixed, still fails or was not tested, with proof.

## Install

For Claude Code:

```bash
git clone https://github.com/JR91387/claude-skill-better-plan-for-testing ~/.claude/skills/better-plan-for-testing
```

Start a new session, then type `/better-plan-for-testing` and what you want tested.

## License

[MIT](LICENSE)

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
