---
name: wcom
description: Put the work you have done on the Wright Commerce job board. Finds the right task or makes one, adds and ticks its steps, writes a work log with every item touched, attaches the outputs, and moves the task on. Use when someone says "update the board", "log this on the board", "put what I did on the board", or when a piece of work is finished.
argument-hint: "[optional: what you did, or the task it belongs to]"
---

# Update the job board

What the person typed after the command, if anything: $ARGUMENTS

You act for the person on the job board through its connection. Its tools are `whoami`, `get_guide`, `get_overview`, `list_tickets`, `add_step` and the rest. The connection may be called `board` or `wcom-board`. Everything you write shows as "Claude for <their name>", and everyone on the board sees it. So: show the plan, get a yes, then write.

When you mention this command to the person, call it `/wcom`.

## 1. Check the connection

- Call `whoami`.
- If there are no board tools, or `whoami` fails, say: "Claude is not connected to the job board yet. Ask Bailey or Tay for your connect command." Then stop.

## 2. Read the guide

- Call `get_guide` for the topics `planning`, `steps`, `reports-and-files` and `etiquette`.
- Also read `past-work` if the work was finished before today, and `paths` if you will move anything.
- The guide is the rulebook. If it and this skill ever differ, follow the guide.

## 3. Work out what was done

Gather it from these, in this order:

1. This conversation: what was made, changed, sent, published or decided, with the files, links and ids involved.
2. What the person typed after the command.
3. Anything the person points you to, such as a folder, a document, a git history or an email. Read only; change nothing.

For each piece of work, note:

- the outcome in one line: what now exists or works;
- the actions, with dates in GMT, and times where they matter;
- every item touched, exactly: file path, page address, ad or campaign id, product, record;
- the outputs to attach: files, screenshots, links;
- any result, with its figure, its date range and its source.

Never invent anything. If something essential is missing, such as the project or a date, ask one short question. Leave out what you cannot confirm.

## 4. Find where it belongs on the board

- Call `get_overview` for the picture.
- Look for a task that already covers this work:
  - `list_tickets`, filtered by project, person or brand;
  - `list_past_tickets` with `q` set to words from the title.
- Call `get_ticket` on the likely match to see its steps.

Then decide with the guide's planning table:

- **Part of an existing task:** add a step, or tick the step it completes.
- **A new outcome:** a new task in the right project, with its parts as steps.
- **Several pieces of work:** handle each one. Do not merge different outcomes into one task.

## 5. Show the plan, then wait

Before any write, show the person a short plan, for example:

```
Task   ARC-002-003  Video 2: live on Facebook and Instagram
  tick   ARC-002-003-004  Edit and sound
  add    step "Captions" (for Tay, due 10 Dec)
  log    work log on ARC-002-003-004: 3 actions, 6 items
  files  2 files, 1 link
  move   task to Check
  note   comment: "Edit done; captions next. @tay"
```

Ask: "Post this to the board?" Write nothing until they say yes. If they ask for changes, change the plan and show it again.

## 6. Write it

Work in this order, and use the paths from each reply:

1. **Task:** `create_ticket` (project, title, description, For, brand, area, deadline), or `update_ticket` (send its `version`).
2. **Steps:** `add_step`, `tick_step` and `place_step`.
3. **Work log:** `add_report` with kind "work-log", on the task or step where the work happened.
   - One line per action, such as "9 Dec 10:40 — Captions written for all six clips."
   - Every affected item, with what happened to it, and before and after for changes.
4. **Outputs:** attach them to that work log with its `report_id`.
   - A file up to about 3 MB: `upload_file`.
   - A bigger file: `create_upload_link`, then PUT the file with curl, then `finish_upload`.
   - A link: `add_link`.
   - Give every file and link a one-line note saying what it is.
5. **Stage:** if the outcome is reached, `move_ticket` to Check (someone should look first) or to Done. If steps are still open, ask whether to tick them too (`tick_steps: true`).
6. **Comment:** leave a short plain comment on each task you changed. Tag @terry, @tay or @bailey only when they need to act.

If a call fails:

- Read the message, fix the input and try once more.
- A version conflict means someone else changed the task: read it again first.
- Never repeat a write unless you are sure it failed. Check the board first.

## 7. Report back

- One line per task: its path, its title and what changed.
- Anything you left out, and why.

## Always

- Plain words. Only what happened. Real dates, in GMT.
- Never post keys, passwords or tokens. Never post private details of customers or leads, such as names, emails or phone numbers. Never post anything the person calls private.
- Change or delete only what the person made, unless they ask and the board allows it.
- One task per outcome, with steps for its parts.
