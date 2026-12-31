<img alt="better-plan-for-testing: a robot finger tapping a phone screen" src=".github/brand/banner.jpg">

Tests a working app the way a real person would use it, including wrong input, keyboard use, accessibility and phone sizes. You get a list of what passed and what failed, with proof and steps to repeat each problem. It reports bugs and does not fix them.

## Example

The names and numbers here are made up.

**You:** `/better-plan-for-testing the new favorites feature`

> I’ll act as a member with 3 made-up tools, on a phone and a desktop, using Playwright, which is already installed. The plan has 7 checks. **Okay to run?**

**You:** go

> **4 of 7 passed.** Favorites work with a mouse but not with a keyboard.
>
> | Task | Result | What happened |
> |---|---|---|
> | Save a tool with the keyboard | **Fail** | Tab skips the heart. Open Tools and press Tab 6 times to see it. |
> | Save while offline | **Fail** | The heart turns red, but nothing is saved and no message appears. |
> | Open Favorites on a phone | **Fail** | The menu covers the link. I got there by typing the address, so this counts as a failure. |
> | Save and remove with a mouse | **Pass** | Still correct after a reload |
> | Tap the heart quickly 5 times | **Pass** | Ends in the right state |
> | View an empty list | **Pass** | Shows a clear message |
> | See another member’s favorites | **Pass** | Blocked, as it should be |
>
> **Not tested:** screen readers and tablets. I repeated each failure once and removed the test members.

## Install

Copy `SKILL.md` into a folder named after the skill, inside your AI tool's skills folder. For Claude Code:

```bash
mkdir -p ~/.claude/skills/better-plan-for-testing
cp SKILL.md ~/.claude/skills/better-plan-for-testing/SKILL.md
```

Start a new session to pick it up.

## Use

Type `/better-plan-for-testing`, or ask for what it does in plain words.

## License

[MIT](LICENSE)
