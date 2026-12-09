# Job board skill for Claude Code

Lets your Claude put the work you have done on the Wright Commerce job board. Claude:

- finds the right task, or makes one;
- adds and ticks its steps;
- writes a work log with every item touched;
- attaches the files and links;
- moves the task on.

It always shows you what it will post first, and posts only when you say yes.

## You need

- Claude Code.
- Claude connected to the job board with your own connect command.
  - To check, ask Claude: "Who am I on the job board?"
  - If it doesn't know, ask Bailey or Tay for your command.

## Install (once)

Paste these two lines in Terminal:

```
claude plugin marketplace add wright-commerce/job-board-skill
claude plugin install wcom@wright-commerce
```

Then start a new Claude Code session.

**Installed the earlier `job-board` version?** Paste these three lines instead, then start a new session:

```
claude plugin uninstall job-board@wright-commerce
claude plugin marketplace update wright-commerce
claude plugin install wcom@wright-commerce
```

## Use

- Type `/wcom` in any Claude Code session, or just say "update the board with what we did".
- You can add a note after the command:
  `/wcom finished the captions for video 2`
- Claude shows the plan: which task, which steps, the work log, the files and any move. Say yes to post it, or tell it what to change.
- Best used at the end of a piece of work, in the same session, so Claude has everything it needs.

## Updates

The skill is updated here, on GitHub. Each change we save here is a new version.

**Turn on automatic updates (once):**

1. In Claude Code, type `/plugin`.
2. Open **Marketplaces** and choose **wright-commerce**.
3. Choose **Turn on auto-update**.

From then on, Claude Code gets the newest version each time it starts.

**Or update by hand** (paste both in Terminal):

```
claude plugin marketplace update wright-commerce
claude plugin update wcom@wright-commerce
```

## What's inside

- `plugins/wcom/skills/wcom/SKILL.md`: the steps Claude follows.
- The board's own rules come from the board itself, through `get_guide`, so they stay current.
