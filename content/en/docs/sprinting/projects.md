---
title : "Projects"
description: "Keep a running total for each project and part, record your sprint counts with project codes, add past sprints, and send your word counts to TrackBear"
lead: "Keep a running word count for a book or other project, with a count for each part, and record your sprint counts for it from Discord."
weight: 34
url: "docs/projects"
keywords: ["projects", "project code", "running total", "chapters", "goals", "words", "sign in", "past sprints", "share image", "TrackBear", "nano 2.0"]
---

Projects keeps a running total of your writing across sprints. A project is a book or anything else you're writing. A project can have parts, such as chapters, and each part has its own word count. You can also set [goals]({{<relref "goals" >}}), such as reaching 50,000 words.

In Discord, you type a project code in a sprint command to record your count for a project or part.

## Set up your projects

The **Projects** screen is on the Sprinto website and in the [Focus Lounge]({{<relref "focus-lounge" >}}), which you open in Discord with {{<slashembed name="lounge" >}}. To open it on the website:

1. Go to [app.sprintobot.com](https://app.sprintobot.com) and press **Sign in with Discord**.
2. When Discord asks, authorize Sprinto. The only thing Sprinto asks Discord for is who you are.
3. Press **projects** in the menu at the top of the page.

You stay signed in for 24 hours. You can't start or join a sprint on the website.

### Add a project and its parts

- Press **Add a project**, then give the project a name, a type such as Book, Screenplay or Thesis, and what it's counted in: words, minutes, pages, chapters, scenes or lines.
- If you started the project before you added it here, type how much you've written in **Starting count**.
- To give the project chapters, scenes or other parts, press **Add a chapter**. In the form, you can change **Kind** to a scene or another part. If most of the project's parts are scenes or other parts, the button says **Add a scene** or **Add a part**. Each part has its own starting count.

A project's total is named after its type, such as "Book total" for a book.

Once a book has chapters or other parts, its settings have **How the book's total is counted**, with two choices:

| Choice | How you update the count |
| --- | --- |
| **Sum of chapter word counts** | Give the count of the chapter you're working on. |
| **Count as one total** | Give the count of the whole book. In sprint commands, use the code for the project, not for a part. |

### Put a part inside another part

Parts normally go directly in a project. To put a part inside another part, such as Chapter 2 inside Part 1:

1. Open **Your settings**, go to the **Advanced** tab and tick **Allow parts inside other parts**. It's off by default.
2. On the project's page, press **Add a chapter** (or **Add a scene** or **Add a part**), and pick the outer part in the **Create inside** drop-down.

A part that's inside another part can't have parts of its own. If you turn the setting off later, existing parts stay where they are.

### The project's log

A project's page has a log of every sprint and record by day, with the part, how much each one added and the running total. When you [update a count without a sprint](#update-a-count-without-a-sprint), the change is saved as a record.

Words you wrote or cut between sprints have their own row under the sprint, such as "+749 words between sprints · total 1,846 words". They aren't part of the sprint's own count. For how Sprinto works them out, see [If your starting count differs from the project's total](#starting-count).

## Project codes

Each project, part and task in Projects has a project code. A project code starts with `#` in a command, and a dot separates the project's code from the part's code. A code matches only your own projects: another writer's `#moby` is the code for one of their projects.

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

If a part is [inside another part](#put-a-part-inside-another-part), its full code has both, such as `#moby.p1.ch2` for Chapter 2 in Part 1. You can leave out `p1` when only one part in Moby's Kicks has the code `ch2`.

Capital letters don't matter, and a full stop or comma straight after the code is ignored.

### See and change codes

At [app.sprintobot.com](https://app.sprintobot.com) or in the Focus Lounge:

- A project's codes are in the **Codes** box in the project's settings. Separate codes with commas. Any of a project's codes works in a command.
- A part's or task's code is in the **Code** box when you edit that part or task.
- A code can have up to 16 letters (a-z) and numbers (0-9), and starts with a letter. `none` and `same` can't be codes, because [`#same`](#same-project) and [`#none`](#no-project) have their own meanings.
- Under each code box are the commands to join a sprint with that code, such as `/join same #moby.ch2` and `/join 1000 #moby.ch2`.

To show codes beside the names of projects, parts and tasks, go to the **Advanced** tab of **Your settings** and tick **Show codes beside project, part and task names**. It's off by default.

## Use a code in a sprint

{{<slash name="join" key0="word-count" val0="1000 #moby.ch2" >}}
{{<alts>}}
{{<atsprinto "join 1000 #moby.ch2" >}}
{{</alts>}}

Join the sprint with a starting count of 1,000 words, and record your count from this sprint for Chapter 2 of Moby's Kicks. Sprinto's reply in the channel names the project and the part:

{{< reply >}}
You have joined with 1,000 starting words for Moby's Kicks / Chapter 2.
{{< /reply >}}

To hide the names from the channel, see [Who sees your project's name](#who-sees-your-projects-name).

If Chapter 2 already has a different total, Sprinto also says how it counts the difference: see [If your starting count differs from the project's total](#starting-count).

Other ways to use a code:

| Command | What it does |
| --- | --- |
| `/join #moby.ch2` | Join with Chapter 2's current total as your starting count, and record your count for Chapter 2. If Chapter 2 has 2,000 words, you join with 2,000 starting words. |
| `/same #moby.ch2` | Join with your last word count, and record your count for Chapter 2 |
| `/words 900 #moby.ch2` | During the sprint: give your count, and record it for Chapter 2 |
| `/words #moby.ch2` | During the sprint: record your current count for Chapter 2, without changing it |

`/join` with a code and no number joins you with a starting count of 0 if the project or part has no count yet, if it's counted in minutes, or if the code is for a task.

When you type `#` in the `/join`, `/same`, `/words` or `/final` box, Sprinto suggests your project codes, with the code from your latest sprint first.

A project code can't go in the `join` part of a {{<slashembed name="sprint" >}} command yet. Start the sprint, then use `/join 1000 #moby.ch2`.

A [to-do]({{<relref "todos" >}}) can't have a project code yet either.

### Join for the same project again {#same-project}

If your last finished sprint was for a project or part, {{<slashembed name="same" >}} joins you for the same one, at your last word count. The reply names it:

{{< reply >}}
You have joined with 500 starting words for Mars Trilogy.
{{< /reply >}}

| You type | What happens |
| --- | --- |
| `/same`, `/join same` or `/join continue` | Join at your last word count, for the project your last sprint was for |
| `/same 1300` | Join at 1,300 words, for the project your last sprint was for |
| `/join 200 #same` or `/join 200 #` | Join at 200 words, for the project your last sprint was for. If your last sprint wasn't for a project, you join for no project. |

`/same 1300` works only if your last sprint was for a project. If it wasn't, you aren't joined, and Sprinto replies "Sorry, `same 1300` needs a sign on the number. Did you mean:" with the button `/same +1300`, which adds 1,300 words to your last word count.

The `/join` and `/same` boxes suggest these commands as you type, with a note after `//` that says what the command does, such as `same // starting count 1,234 for Chapter 2 in Moby's Kicks`. Sprinto ignores everything after `//`.

Your last project isn't brought back in these cases:

- You type `/same todos`, which brings back your [unfinished to-dos]({{<relref "todos" >}}#bring-back-unfinished-to-dos).
- You join in the Focus Lounge, where you pick the project on the join card.
- You've archived the project since your last sprint.

If you're already in the sprint, `/same` gives a word count, and your count stays with the project it was for. `/join same` doesn't keep the project: your count is then for no project.

### Join for no project {#no-project}

`/join` on its own, or with only a number, such as `/join 200`, joins you for no project. If you had joined the same sprint with a code, your count is no longer recorded for the project. With the slash command, only you see:

{{< reply ephemeral="1" >}}
Your count is no longer for Chapter 2 in Moby's Kicks because you joined without a code. To count it for Chapter 2 again, use `/join 200 #moby.ch2`.
{{< /reply >}}

With `@Sprinto join 200`, Sprinto's reply doesn't mention the change.

`/words` and `/final` don't need the code once you've joined with it: your count stays with the project. To take your count off the project, add `#none` to the command. `no project` works too.

| You type | What happens |
| --- | --- |
| `/words 800 #none` | During the sprint: give your count, and take it off the project |
| `/same #none` | Join at your last word count, for no project |

### Who sees your project's name

When you join with a code, the channel sees the names of the project and the part in three places: Sprinto's reply, the 📣 Participants list and the scoreboard. A name longer than 20 characters is shortened in the middle.

To hide the names for one project, open the project's settings. Under **Show beside your count on the sprint board**, untick **Book name**, **Chapter name** or both. The wording follows your project's type and parts, so you might see **Scene name** or **Part name**. Both are ticked by default.

The names are also hidden in a channel where an admin has turned off [**Show to-do text**]({{<relref "todos" >}}#show-to-do-text).

When the channel's reply doesn't name your project, a slash command adds a line that only you see:

{{< reply ephemeral="1" >}}
Your count is for Chapter 2 in Moby's Kicks.
{{< /reply >}}

You also see this line after a count with a code, such as `/words 900 #moby.ch2`, because the channel's reply to a word count never names the project. With a code for a task, the line is `Your sprint is on the task Copy edit in Moby's Kicks.`

Replies to `@Sprinto` commands are posted in the channel, so two things are different:

- In a channel where an admin has turned off **Show to-do text**, `@Sprinto same` doesn't bring back your last project.
- If Sprinto refuses a command that has a code, or you [update a count without a sprint](#update-a-count-without-a-sprint), the reply shows the code you typed in place of the project's name.

### If your starting count differs from the project's total {#starting-count}

When you join with a code and a number, the number might not match the total that the project or part already has. Sprinto decides what the difference means, tells you, and lets you change it. For example, when Mars Trilogy has 168,244 words:

| You type | Sprinto says | Mars Trilogy's total |
| --- | --- | --- |
| `/join 168500 #mars` | "Since your last count, 256 words were written." | Goes up to 168,500 words, before this sprint's words are added |
| `/join 165186 #mars` | "Since your last count, 3,058 words were cut." | Goes down to 165,186 words, before this sprint's words are added |
| `/join 150000 #mars` | "Your count is 18,244 below the project's, so only this sprint's words will be added." | Stays at 168,244 words. Only the words you write in this sprint are added. |

How Sprinto reads your count:

- **Higher count:** you wrote words between sprints, so they're added to the total. But if your count is more than double the total and at least 1,000 words over it, Sprinto takes it to be for a different document, and only this sprint's words are added.
- **Up to 10% lower:** you cut words between sprints, so they're taken off the total. But if your last sprint on the project also ended below its total, only this sprint's words are added, and Sprinto says "As in your last sprint, only this sprint's words will be added."
- **More than 10% lower:** your count is for a different document, so only this sprint's words are added.

With a slash command, only you see the message. With `@Sprinto`, the message is part of the reply in the channel, and only you can use its choices.

If Sprinto chose correctly, press **Okay** to close the choices. To change it, use the drop-down, **Other ways to count this**. For `/join 165186 #mars`, the choices are:

| Choice | What it does |
| --- | --- |
| **Count the cut (current)** | "Mars Trilogy goes down to 165,186 words." |
| **Add only this sprint's words** | "Mars Trilogy stays at 168,244 words." |

The choice in use is first in the list and is marked "(current)". When your count is higher than the total, the list has **Count the words written** in place of **Count the cut**.

To choose as you join, add `total` or `start`:

| You type | What it means |
| --- | --- |
| `/join 165186 total #mars` | 165,186 words is the project's total now |
| `/join 165186 start #mars` | 165,186 words is only your starting count for this sprint. Only this sprint's words are added to the project. |

With either word, the message has only the **Okay** button.

Sprinto doesn't show the message if your number matches the total, if your number is 0, if the project or part has no count yet, or if the difference is more than 100,000 words.

In the Focus Lounge, you choose on the join card: see [If your starting count differs from the project's total]({{<relref "focus-lounge" >}}#project-difference).

### A hashtag that isn't one of your codes

A hashtag is read as a project code only if it's `#none`, `#same` or the start of one of your codes. `/join 500 #amwriting` joins you with a starting count of 500, as usual. If you have any projects, Sprinto adds this line:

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

Use one project code per command. Two codes for the same project or part are fine, but codes for two different ones are refused, and so is a code with `#none` or `#same`:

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

## Add past sprints

**Past sprints** lists the sprints you've joined, including sprints from before you used Projects. Use it to add earlier sprints to a project. Open it at [app.sprintobot.com/past-sprints](https://app.sprintobot.com/past-sprints), from the Projects screen, or with **Add past sprints** on a project's page.

1. Press **Add to a project**. Sprinto groups your sprints into runs. A run is a series of sprints where each one starts at or near the word count the last one ended on, so a run is usually one document.
2. Tick the runs that belong to the project, and pick the project or part.
3. Press the button at the end, which says how many sprints it adds, such as **Add 12 sprints**.

To take all of those sprints out of the project again, press **Undo** in the message you see after adding them. Later, **Undo** is on the project's page, beside "Added from Past sprints on" and the date.

- Sprints that started at 0 words are in a separate group, because Sprinto can't tell which document they were for.
- A sprint that's already in a project isn't added twice.
- The first time you open the page, loading older sprints can take up to 15 minutes. You can leave the page while they load.
- On the website, you can download the list as a CSV or JSON file.

### Skipped sprints

Sprinto skips sprints that look like a mistake or a duplicate. To include a skipped sprint, tick its row. A sprint with more than 100,000 words is added with 0 words. A sprint is skipped if:

- you wrote 300 or more words a minute, or more than 100,000 words in the sprint
- its end count is the same as its start count, or lower
- it's a duplicate of a sprint that you joined in two channels at once

## Share an image of your progress {#share-image}

On a project's page, the **Writing** card shows your words as a chart or a calendar. To make a picture of it, press **Share image**, then choose a time period, a size (Square, Wide, Portrait or Story), a design and stickers.

- **On the website:** press **Download PNG** or **Copy image**. You can also download a calendar as an animated GIF.
- **In the Focus Lounge:** press **Send PNG to DMs** or **Send GIF to DMs**. Sprinto sends the image to you in a direct message, and nobody else sees it.

If your Discord settings block direct messages from Sprinto, the image can't be sent. To allow them, open the Privacy Settings of a server you share with Sprinto and turn on Direct Messages.

## Send your word counts to TrackBear or nano 2.0 {#trackbear}

Sprinto can send your word counts to TrackBear, nano 2.0 or another site that works like TrackBear. To connect a site:

1. At the bottom of the list on the Projects screen, press **Connect TrackBear** and pick the site.
2. On the other site, create an API key and copy it.
   - **TrackBear:** open API Keys from the user menu, and create a key that never expires.
   - **nano 2.0:** open Settings or Profile, and under API keys press "Create an API key".
3. Paste the key into Sprinto. Sprinto stores the key encrypted, and afterwards shows only its last 4 characters.

Then choose what to send. You can use both of these at once, and nothing is sent twice:

- **One project:** on the project's page, press **Link to a TrackBear project** and pick the project on the other site. You can also send the records already in the project. If you've already typed those words into TrackBear yourself, leave that choice unticked, or they're counted twice.
- **Everything you write:** press **Start sending**, then pick a project on the other site and a first day. Sprinto sends one entry a day with all the words you wrote, including words from sprints with no project. To stop, press **Stop sending**. What was already sent stays on the other site. nano 2.0 accepts only days that are in an event you've joined there.

To bring progress from a TrackBear project into Sprinto, press **Import from TrackBear**.

If the other site refuses your key, sending pauses and the card on the Projects screen says so. Press **Replace API key** and paste a new key.

To stop using the site, press **Disconnect TrackBear** (the button has the name of your site). This deletes the key from Sprinto and leaves your progress on the other site.

## See also

- [Goals]({{<relref "goals" >}}): set a goal for your writing, and see your progress
- [During the sprint]({{<relref "words" >}}): join, give your word count, and fix a count after the scoreboard
- [To-dos]({{<relref "todos" >}}): join a sprint with something you're doing that isn't a word count
- [Focus Lounge]({{<relref "focus-lounge" >}}): the panel inside Discord that has the Projects screen
- [Sprint (all options)]({{<relref "sprint" >}}): every option for `/sprint`
