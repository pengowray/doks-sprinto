---
title : "Projects"
description: "Keep a running total for each project and part, and record your sprint counts with project codes"
lead: "Keep a running word count for a book or other project, with a count for each part, and record your sprint counts for it from Discord."
weight: 34
url: "docs/projects"
keywords: ["projects", "project code", "running total", "chapters", "goals", "words"]
---

Projects keeps a running total of your writing across sprints. A project is a book or anything else you're writing. A project can have parts, such as chapters, and each part has its own word count. You can also set goals, such as reaching 50,000 words.

In Discord, you type a project code in a sprint command to record your count for a project or part.

## Set up your projects

Set up your projects at [app.sprintobot.com](https://app.sprintobot.com): sign in with Discord and open **Projects**. In Discord, the Focus Lounge has the same Projects screen: open it with {{<slashembed name="lounge" >}}.

A project's total is named after its type, such as "Book total" for a book.

## Project codes

Each project, part and task in Projects has a project code. A project code starts with `#` in a command, and a dot separates the project's code from the part's code.

The examples on this page use two projects: Moby's Kicks, with the code `moby`, and Mars Trilogy, with the code `mars`. Both codes were typed into the **Codes** box, so they differ from the codes Sprinto makes by default. Chapter 2 of Moby's Kicks has the code `ch2`, so `#moby.ch2` is the code for Chapter 2 of Moby's Kicks.

### How codes are made

Sprinto makes a code for each new project, part and task:

- **Project:** the first letter of its name. A first word such as "The" or "A" is skipped. Moby's Kicks gets `m`. If another of your projects already has a code starting with that letter, the new project's code is the first word of its name, such as `mars` for Mars Trilogy.
- **Part:** a short form of the part's kind and its number. Chapter 2 gets `ch2`, Part One gets `p1`, and Act III gets `act3`. A part without a number gets the first word of its name, skipping a first word such as "The": The Storm gets `storm`. If two parts directly inside the same project or part would get the same code, the second one gets a letter, such as `ch2b`.
- **Task:** the first word of its name. A task called Copy edit gets `copy`. A task in Projects is a job on the project, such as copy-editing. It has a code but no word count, and it isn't the same as a sprint [to-do]({{<relref "todos" >}}).

A code stays the same when you rename the project, part or task. You can change any code, and a project can have up to 5 codes: see [See and change codes](#see-and-change-codes).

### Short forms

You can type less than the full code:

| You type | Means |
| --- | --- |
| `#mo.ch2` | `#moby.ch2`. Any start of a project code works, as long as only one of your project codes starts with it. |
| `#moby.2` | Chapter 2: a number after the dot means the part with that number. |
| `#moby` | For a project counted by its parts: the part you last sprinted on in that project, or else its first part that isn't marked complete |

`#m.ch2` is refused here, because both `moby` and `mars` start with `m`.

If a part is inside another part, its full code has both, such as `#moby.p1.ch2` for Chapter 2 in Part 1. You can leave out `p1` when only one part in Moby's Kicks has the code `ch2`.

Capital letters don't matter, and a full stop or comma straight after the code is ignored.

### See and change codes

At [app.sprintobot.com](https://app.sprintobot.com) or in the Focus Lounge:

- A project's codes are in the **Codes** box in the project's settings. Separate codes with commas. Any of a project's codes works in a command.
- A part's or task's code is in the **Code** box when you edit that part or task.
- A code can have up to 16 letters (a-z) and numbers (0-9), and starts with a letter.
- Under each code box are the commands to join a sprint with that code, such as `/join same #moby.ch2` and `/join 1000 #moby.ch2`.

To show codes beside the names of projects, parts and tasks, go to the **Advanced** tab of **Your settings** (or the Focus Lounge's **Settings**) and tick **Show codes beside project, part and task names**. It's off by default.

### Codes are private

A project code only matches your own projects. Another writer's `#moby` is the code for one of their projects, and a hashtag such as `#amwriting` only does something if it's the start of one of your codes.

When you use an `@Sprinto` command, Sprinto's reply is posted in the channel, so the reply shows the code you typed in place of the project's name, and the channel doesn't see your project's name.

## Use a code in a sprint

{{<slash name="join" key0="word-count" val0="1000 #moby.ch2" >}}
{{<alts>}}
{{<atsprinto "join 1000 #moby.ch2" >}}
{{</alts>}}

Join the sprint with a starting count of 1,000 words, and record your count from this sprint for Chapter 2 of Moby's Kicks. With the slash command, Sprinto adds a line that only you see:

{{< reply ephemeral="1" >}}
Your count is for Chapter 2 in Moby's Kicks.
{{< /reply >}}

With a code for a task, the line is `Your sprint is on the task Copy edit in Moby's Kicks.`

Other commands take a code too:

| Command | What it does |
| --- | --- |
| `/join #moby.ch2` | Join with a starting count of 0, with your count for Chapter 2 |
| `/same #moby.ch2` | Join with your last word count, with your count for Chapter 2 |
| `/words 900 #moby.ch2` | During the sprint: give your count, and record it for Chapter 2 |
| `/words #moby.ch2` | During the sprint: record your current count for Chapter 2, without changing it |

A project code can't go in the `join` part of a {{<slashembed name="sprint" >}} command yet. Start the sprint, then use `/join 1000 #moby.ch2`.

A [to-do]({{<relref "todos" >}}) can't have a project code yet either.

### A hashtag that isn't one of your codes

`/join 500 #amwriting` joins you with a starting count of 500, as usual. If you have any projects, Sprinto adds this line:

{{< reply ephemeral="1" >}}
`#amwriting` isn't one of your project codes, so your count isn't recorded for a project.
{{< /reply >}}

With a slash command, only you see the line, and a second line lists your codes, such as ``Your project codes: `#moby`, `#mars` ``. With an `@Sprinto` command, the line is added to Sprinto's reply in the channel. If you have no projects, Sprinto says nothing about the hashtag.

### Refused codes

If a code matches more than one project or part, or matches a project but none of its parts, Sprinto refuses the whole command, so you aren't joined. For example:

{{< reply >}}
Sorry, `#m` is the start of more than one of your project codes.
{{< /reply >}}

{{< reply ephemeral="1" >}}
Sorry, nothing in Moby's Kicks has the code `ch9`.
{{< /reply >}}

With a slash command, the reply also lists the codes that match.

Use one project code per command. Two codes for the same project or part are fine, but codes for two different ones are refused:

{{< reply ephemeral="1" >}}
Sorry, you used 2 project codes in one command. Use only one.
{{< /reply >}}

## Update a count without a sprint

When no sprint is running, `/words` with a project code changes the count in Projects:

{{<slash name="words" key0="count" val0="2300 #moby.ch2" >}}

This sets Chapter 2's count to 2,300 words:

{{< reply ephemeral="1" >}}
Chapter 2 in Moby's Kicks updated: 2,300 words (300 new)
Book total: 3,300 words
{{< /reply >}}

The second line is the total for the whole project, named after the project's type. A code for a whole project gets only the first line. With an `@Sprinto` command, the reply shows codes in place of names, such as `` `#moby.ch2` updated: 2,300 words (300 new) ``.

| You type | What happens |
| --- | --- |
| `/words 2300 #moby.ch2` | Set Chapter 2's count to 2,300 words |
| `/words +300 #moby.ch2` | Add 300 words to Chapter 2 |
| `/words 200 new #mars` | Add 200 words to Mars Trilogy |
| `/words -700 #mars` | Delete 700 words from Mars Trilogy: `Mars Trilogy updated: 40,000 words (700 deleted from 40,700)` |
| `/words #moby.ch2` | Show the count: `Current count for Chapter 2 in Moby's Kicks: 2,000 words` |

Each change is saved in Projects as a record at the current time, the same as adding a record on the project's page.

A change can be up to 100,000 words. A bigger change is refused:

{{< reply ephemeral="1" >}}
Sorry, Sprinto can't record a change of 200,000 words. The limit is 100,000 words per change.
{{< /reply >}}

### When Sprinto asks first

If a new total would delete a large part of the count, Sprinto asks which you meant, with a button for each choice:

{{< reply ephemeral="1" >}}
Sorry, setting the count for Chapter 2 in Moby's Kicks to 300 words would delete 1,700 of its 2,000 words.
{{< /reply >}}
{{< buttons >}}
{{< button "/words +300 #moby.ch2 → 2,300 words (300 new)" >}}
{{< button "/words 300 please #moby.ch2 → 300 words (1,700 deleted)" >}}
{{< /buttons >}}

The first button adds 300 words, and the second sets the count to 300 words. Typing `please` does the same as the second button: `/words 300 please #moby.ch2`. A small drop, such as from 300 to 280 words, is saved straight away.

`/words 0 #moby.ch2` also asks first when the count is 50 words or more, with one button: `/words 0 please #moby.ch2 → 0 words (2,000 deleted)`.

### Codes that have no count

A task has no word count:

{{< reply ephemeral="1" >}}
Sorry, `#moby.copy` is the code for a task, and a task has no count of its own. Use the code for a part or for the project.
{{< /reply >}}

### /join with no sprint

`/join 1000 #moby.ch2` with no sprint running offers to update the count with `/words`:

{{< reply ephemeral="1" >}}
Sorry, no sprint is running here. Type `/sprint` to start one.
`/words` updates the count for Chapter 2 in Moby's Kicks without a sprint:
{{< /reply >}}
{{< buttons >}}
{{< button "/words 1000 #moby.ch2" >}}
{{< /buttons >}}

If the hashtag isn't one of your codes, Sprinto gives the usual reply when no sprint is running.

## See also

- [During the sprint]({{<relref "words" >}}): join, give your word count, and fix a count after the scoreboard
- [To-dos]({{<relref "todos" >}}): join a sprint with something you're doing that isn't a word count
- [Sprint (all options)]({{<relref "sprint" >}}): every option for `/sprint`
