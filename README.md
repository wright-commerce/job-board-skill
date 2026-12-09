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
claude plugin install job-board@wright-commerce
```

Then start a new Claude Code session.

## Use

- Type `/job-board:update-board`, or just say "update the board with what we did".
- You can add a note after the command:
  `/job-board:update-board finished the captions for video 2`
- Claude shows the plan: which task, which steps, the work log, the files and any move. Say yes to post it, or tell it what to change.
- Best used at the end of a piece of work, in the same session, so Claude has everything it needs.

## Update

```
claude plugin marketplace update wright-commerce
claude plugin update job-board@wright-commerce
```

## What's inside

- `plugins/job-board/skills/update-board/SKILL.md`: the steps Claude follows.
- The board's own rules come from the board itself, through `get_guide`, so they stay current.
