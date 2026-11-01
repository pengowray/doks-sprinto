---
title : "To-dos"
description: "Join a sprint with a to-do, say how it went, and see to-dos on the scoreboard"
lead: "Join a sprint with something you're doing that isn't a word count, such as washing up or editing pages, and say how it went at the end."
weight: 32
url: "docs/todos"
keywords: ["to-do", "todo", "doing", "task", "todo-progress", "task-progress"]
---

A to-do is something you're doing in a sprint that isn't a word count, or isn't only a word count: washing up, outlining, editing ten pages. Join the sprint with it:

{{<slash name="join" key0="word-count" val0="todo washing up" >}}

Sprinto replies:

{{< reply >}}
{{< mention "alex" >}} has joined, doing {{<todobox underway>}} washing up.
{{< /reply >}}

When time's up, say how it went with {{<slashembed name="todo-progress" >}}. The scoreboard shows your to-dos after your word count, or on their own if you have no word count.

## Join with a to-do

{{<slash name="join" key0="word-count" val0="todo washing up" >}}
{{<alts>}}
{{<slash name="join" key0="word-count" val0="to-do washing up" >}}
{{<slash name="join" key0="word-count" val0="doing washing up" >}}
{{<slash name="join" key0="word-count" val0="i'm doing washing up" >}}
{{<atsprinto "todo washing up" >}}
{{<atsprinto "doing washing up" >}}
{{<atsprinto "join todo washing up" >}}
{{</alts>}}

Everything after `todo` is one to-do. `/join todo knitting packing` is one to-do called "knitting packing". To have two to-dos, add them one at a time: see [Add more to-dos](#add-more-to-dos).

A number after the to-do is part of its name, so `/join todo chapter 3` is a to-do called "chapter 3". For a to-do with an amount, such as pages to edit, see [Amounts](#amounts).

If you left the sprint and join again with a to-do, Sprinto replies "@alex has rejoined, doing {{<todobox underway>}} cards."

Joining with a to-do doesn't change your last word count, so a later {{<slashembed name="same" >}} still uses the last count you gave.

To start a sprint and join it with a to-do in one command, end the sprint command with `/join todo` and the to-do:

{{<slash name="sprint" key0="options" val0="15 /join todo art" >}}

Sprinto starts the sprint and posts your join, with the join command above it:

{{< reply >}}
↳ /join todo art
{{< mention "alex" >}} has joined, doing {{<todobox underway>}} art.
{{< /reply >}}

### Add more to-dos

If you're already in the sprint, `/join todo` adds another to-do, and you keep your word count:

{{<slash name="join" key0="word-count" val0="todo ironing" >}}

{{< reply >}}
{{< mention "alex" >}} is also doing {{<todobox underway>}} ironing.
{{< /reply >}}

You can have up to 5 to-dos in a sprint, or 4 if you also have a word count. A to-do over the limit isn't added, and only you see the reply:

{{< reply ephemeral="1" >}}
Sorry, “six” was not added. You can have up to 5 to-dos in a sprint.
{{< /reply >}}

With a word count, the reply ends `You can have up to 4 to-dos in a sprint when you also have a word count.`

Each sprint starts with no to-dos. To bring back the to-dos you didn't finish last time, use [`/same todos`](#bring-back-unfinished-to-dos).

### Long names

A to-do's name can be up to 60 characters, and a longer name is cut to 60. In Discord, a name longer than 20 characters is shortened in the middle: `Copy edit the whole manuscript` is shown as `Copy … manuscript`. The Focus Lounge shows the whole name.

## Amounts

To give a to-do an amount, end it with how much you've done so far, a slash, and how much you're aiming for:

{{<slash name="join" key0="word-count" val0="todo edit 2/10 pages" >}}

This to-do starts at 2 pages out of 10:

{{< reply >}}
{{< mention "alex" >}} has joined, doing {{<todobox underway>}} edit 2/10 pages.
{{< /reply >}}

The word after the numbers, such as `pages`, is optional: `wash up 2/10` works too.

To update the amount during the sprint, type the to-do again with the new number:

{{<slash name="join" key0="word-count" val0="todo edit 5/10 pages" >}}
{{<alts>}}
{{<slash name="join" key0="word-count" val0="todo edit 5" >}}
{{</alts>}}

The short form with only a number works for a to-do that already has an amount. Only you see the reply: "Noted: {{<todobox some>}} edit 5/10 pages". The box fills as you get closer to the amount. When you reach the amount, the to-do is marked Done, and the reply is "Noted: {{<todobox done>}} edit 10/10 pages".

## Say how it went

{{<slash name="todo-progress" >}}
{{<alts>}}
{{<atsprinto "todo-progress" >}}
{{<atsprinto "progress" >}}
{{<atsprinto "taskdone" >}}
{{<atsprinto "task-progress" >}}
{{</alts>}}

`/todo-progress` lists your to-dos, and only you see it. For each to-do, pick one of three answers: **Done**, **Got somewhere** or **Not this time**. With one to-do, the list shows its name and three buttons:

{{< reply ephemeral="1" >}}
knitting
{{< /reply >}}
{{< buttons >}}
{{< button "Done" >}}
{{< button "Got somewhere" >}}
{{< button "Not this time" >}}
{{< /buttons >}}

With several to-dos, each has its own drop-down. When you answer, Sprinto replies "Noted: {{<todobox done>}} knitting".

If anyone in the sprint has a to-do, Sprinto adds a line under the time's-up message:

{{< reply >}}
Doing to-dos? Say how they went with `/todo-progress`.
{{< /reply >}}

- If you have only to-dos and no word count, Sprinto stops waiting for you once you've answered all of them after time's up.
- You can still answer while late edits are open, and Sprinto updates the posted scoreboard.
- After the sprint, `/todo-progress` lists your to-dos from the past day, up to 5 of them.

If you had no to-dos, Sprinto replies with an example to add one. The example to-do changes each time:

{{< reply ephemeral="1" >}}
You had no to-dos in this sprint. Try `/join todo Reading` to add one.
{{< /reply >}}

## On the scoreboard

On the scoreboard, your to-dos come after your word count, separated by `·`. A row shows the names of up to 3 to-dos. With more than 3, the row says how many there are. If you have to-dos and no word count, your row has no rank and comes after the ranked rows:

{{< reply >}}
🏆 **CONGRATS EVERYONE**

&nbsp;&nbsp;&nbsp;&nbsp;`1.` {{< mention "alex" >}} — **640 words** (32 wpm) · {{<todobox done>}} Outline
&nbsp;&nbsp;&nbsp;&nbsp;`2.` {{< mention "jo" >}} — **200 words** (10 wpm) · 🔳 **4 to-dos**
&nbsp;&nbsp;&nbsp;&nbsp;`  ` {{< mention "sam" >}} — {{<todobox not>}} Dishes
{{< /reply >}}

The box before each to-do shows its answer:

| Box | Answer |
| --- | --- |
| {{<todobox done>}} | Done |
| {{<todobox some>}} | Got somewhere |
| {{<todobox not>}} | Not this time |
| {{<todobox underway>}} | No answer yet |

A to-do with an amount has a box that fills as the count gets closer to the amount.

The 📣 Participants list on Sprinto's sprint messages shows to-dos too, such as `@alex (100; emails, cook)` for a writer with a starting count of 100 and two to-dos.

## Bring back unfinished to-dos

{{<slash name="same" key0="adjustment" val0="todos" >}}
{{<alts>}}
{{<slash name="join" key0="word-count" val0="same todos" >}}
{{<atsprinto "same todos" >}}
{{</alts>}}

{{<slashembed name="same" >}} on its own repeats only your word count. `/same todos` joins you with your last word count and adds the to-dos you didn't finish in your last sprint: the ones not marked Done, and not at their amount.

- It brings back to-dos from your most recent sprint, if that sprint was in the past 7 days.
- It works when you join the sprint. If you're already in the sprint, `todos` adds nothing.
- The limit of 5 to-dos, or 4 with a word count, still applies.

{{< reply >}}
You have joined with 1,200 starting words.
{{< mention "alex" >}} is also doing {{<todobox underway>}} washing.
{{< /reply >}}

## To-dos and project codes

A to-do can't have a [project code]({{<relref "projects" >}}) yet. Sprinto refuses the command, and only you see the reply:

{{< reply ephemeral="1" >}}
Sorry, a to-do can't have a project code yet. Join with `/join todo plot notes`, without `#moby`.
{{< /reply >}}

A hashtag that isn't one of your project codes stays in the to-do's name. For `/join todo wash up #amwriting`, Sprinto replies "@alex has joined, doing {{<todobox underway>}} wash up #amwriting."

## In the Focus Lounge

In the Focus Lounge, opened with {{<slashembed name="lounge" >}}, you can also add to-dos to a sprint you've joined and say how they went.

In the Focus Lounge, **Use a goal** opens a list of your goals from [Projects]({{<relref "projects" >}}) that the sprint counts toward. Pick one to add it as a to-do, such as "Reach 50,000 words". A word count you give in Discord that reaches the goal marks that to-do Done.

## Show to-do text

{{<tag-admin>}}

The **Show to-do text** setting is on by default. With it off, the room sees only how many to-dos each writer has: the scoreboard shows "{{<todobox done>}} 1 to-do, {{<todobox underway>}} 2 to-dos", and the join message says "@alex has joined, doing {{<todobox underway>}} 1 to-do." Replies that only the writer sees, such as {{<slashembed name="todo-progress" >}}, still show the words.

A Sprint Admin can change it for the server or one channel in {{<slashembed name="settings server" >}} or {{<slashembed name="settings channel" >}}, on the server's settings page at [app.sprintobot.com](https://app.sprintobot.com), or by typing {{<atsprintoembed "settings todotext off" >}}. See [Settings]({{<relref "settings" >}}).

## See also

- [During the sprint]({{<relref "words" >}}): join, give your word count, and fix a count after the scoreboard
- [Projects]({{<relref "projects" >}}): a running total for each project, and project codes for your sprint counts
- [Sprint (all options)]({{<relref "sprint" >}}): every option for `/sprint`
