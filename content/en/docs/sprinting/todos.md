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

Each sprint starts with no to-dos, except in a chain, where your to-dos can stay with you for the next round: see [In a chain](#in-a-chain). To bring back the to-dos you didn't finish last time, use [`/same todos`](#bring-back-unfinished-to-dos).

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

`/todo-progress` lists your to-dos, and only you see it. For each to-do, pick one of three answers: **Done**, **Got somewhere** or **Not this time**. While you're in the sprint, you can also choose **Remove from this sprint**. With one to-do, the list shows its name and a button for each choice:

{{< reply ephemeral="1" >}}
knitting
{{< /reply >}}
{{< buttons >}}
{{< button "Done" >}}
{{< button "Got somewhere" >}}
{{< button "Not this time" >}}
{{< button "Remove from this sprint" >}}
{{< /buttons >}}

With several to-dos, each has its own drop-down with the same choices. When you answer, Sprinto replies "Noted: {{<todobox done>}} knitting". When you remove a to-do, Sprinto replies "Removed from this sprint: {{<todobox underway>}} knitting".

If anyone in the sprint has a to-do they haven't answered yet, Sprinto adds a line under the time's-up message:

{{< reply >}}
Doing to-dos? Say how they went with `/todo-progress`.
{{< /reply >}}

- Until late edits close, `/todo-progress` lists the to-dos from the sprint that just ended. If you answer or change an answer, Sprinto updates the posted scoreboard.
- After late edits close, `/todo-progress` lists up to 5 to-dos that you've worked on in any sprint in the past day.

If you had no to-dos, Sprinto replies with an example to add one. The example to-do changes each time:

{{< reply ephemeral="1" >}}
You had no to-dos in this sprint. Try `/join todo Reading` to add one.
{{< /reply >}}

## When Sprinto marks you done {#marked-done}

If you joined with to-dos and no word count, Sprinto stops waiting for you once you've said how your to-dos went:

- If you've answered all your to-dos when time's up, or you answer the last one after time's up, Sprinto marks you done straight away.
- If you answer only some of your to-dos after time's up, Sprinto marks you done 10 seconds after your last answer. If you give a word count, leave the sprint or join again within those 10 seconds, Sprinto doesn't mark you done.
- If you don't want to answer the rest, press **Done updating** under the list in `/todo-progress`. The button is there after time's up, while word counts are being collected.

A to-do that has reached its amount, such as 10/10 pages, counts as answered.

Sprinto posts in the channel:

{{< reply >}}
{{< mention "alex" >}} Marked done. {{<todobox done>}} washing up, {{<todobox underway>}} edit chapter 3
{{< /reply >}}

A to-do you didn't answer has the "No answer yet" box, as on the [scoreboard](#on-the-scoreboard). If Sprinto marks several writers done at the same moment, one message lists them all.

If you also have a word count, Sprinto waits for your count as usual, even when all your to-dos are answered. You can still press **Done updating**. Sprinto then replies "You've been marked done (though you also have a word count you can update)."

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

The 📣 Participants list on Sprinto's sprint messages shows to-dos too, such as `@alex (100; ironing, cook)` for a writer with a starting count of 100 and two to-dos.

## Bring back unfinished to-dos

{{<slash name="same" key0="adjustment" val0="todos" >}}
{{<alts>}}
{{<slash name="join" key0="word-count" val0="same todos" >}}
{{<atsprinto "same todos" >}}
{{</alts>}}

{{<slashembed name="same" >}} on its own doesn't bring back your to-dos. `/same todos` joins you with your last word count and adds the to-dos you didn't finish in your last sprint: the ones not marked Done, and not at their amount.

- It brings back to-dos from your most recent sprint, if that sprint was in the past 7 days.
- It works when you join the sprint. If you're already in the sprint, `todos` adds nothing.
- The limit of 5 to-dos, or 4 with a word count, still applies.
- `/same todos` doesn't bring back the project from your last sprint. `/same` on its own does: see [Join for the same project again]({{<relref "projects" >}}#same-project).

{{< reply >}}
You have joined with 1,200 starting words.
{{< mention "alex" >}} is also doing {{<todobox underway>}} washing.
{{< /reply >}}

## In a chain

In a [chain]({{<relref "chains" >}}), put `all` or `next` before `todo`. Every word after `todo` is part of the to-do's name.

| You type | What happens |
| --- | --- |
| `/join all todo sewing` | Join every round that's left, with that to-do. Sprinto replies "@alex has joined for all 3 rounds, doing {{<todobox underway>}} sewing." |
| `/join next todo sewing` | During a round: join the next round with that to-do. Sprinto replies "You're in for round 2. It starts at 10:30. Your to-do for round 2 is {{<todobox underway>}} sewing." |
| `/join todo sewing` | Join this round only, with that to-do. You start the next round with no to-dos. |

With `all` or `next`, your to-dos stay with you in the next round, with the answers you've already given. If you leave with {{<slashembed name="leave" >}}, you don't join the later rounds, and the to-dos you added for the next round with `next` are removed. If you join the same round again, you still have the to-dos you had in it.

In a sprint that isn't a chain, `/join all todo sewing` is the same as `/join todo sewing`.

## Remove your to-dos

{{<slash name="join" key0="word-count" val0="clear todos" >}}
{{<alts>}}
{{<slash name="join" key0="word-count" val0="remove todos" >}}
{{<slash name="join" key0="word-count" val0="no todos" >}}
{{<slash name="words" key0="count" val0="clear todos" >}}
{{</alts>}}

Remove all your to-dos from the sprint you're in. You stay in the sprint and keep your word count. Only you see the reply:

{{< reply ephemeral="1" >}}
Removed your to-dos from this sprint: {{<todobox done>}} washing, {{<todobox underway>}} ironing
{{< /reply >}}

To remove only one to-do, use {{<slashembed name="todo-progress" >}} and choose **Remove from this sprint**.

## To-dos and project codes

A to-do can't have a [project code]({{<relref "projects" >}}) yet. Sprinto refuses the command, and only you see the reply:

{{< reply ephemeral="1" >}}
Sorry, a to-do can't have a project code yet. Join with `/join todo plot notes`, without `#moby`.
{{< /reply >}}

A hashtag that isn't one of your project codes stays in the to-do's name. For `/join todo wash up #amwriting`, Sprinto replies "@alex has joined, doing {{<todobox underway>}} wash up #amwriting."

## In the Focus Lounge

In the [Focus Lounge]({{<relref "focus-lounge" >}}), opened with {{<slashembed name="lounge" >}}, you can join a sprint with to-dos, add to-dos to a sprint you've joined, and say how they went. The Focus Lounge has four answers: **Not this time**, **Underway**, **Got somewhere** and **Done**.

After you join a sprint, **Use a goal** on the **+** tab opens a list of your [goals]({{<relref "goals" >}}) that the sprint counts toward. Pick one to add it as a to-do, such as "Reach 50,000 words", or "1,667 words today" for a daily goal. A word count that reaches a goal in words marks the to-do Done, whether you give it in Discord or in the Focus Lounge. See [Work toward a goal in a sprint]({{<relref "goals" >}}#use-a-goal).

A to-do you add in the Focus Lounge can also be for a task in [Projects]({{<relref "projects" >}}). For this to-do, `/todo-progress` has another button, such as **Done, and Copy edit is finished**, which marks the to-do Done and finishes the task in Projects.

## Show to-do text

{{<tag-admin>}}

The **Show to-do text** setting is on by default. With it off, the room sees only how many to-dos each writer has: the scoreboard and the [Marked done](#marked-done) message show "{{<todobox done>}} 1 to-do, {{<todobox underway>}} 2 to-dos", and the join message says "@alex has joined, doing {{<todobox underway>}} 1 to-do." Replies that only the writer sees, such as {{<slashembed name="todo-progress" >}}, still show the words. The names of writers' [projects]({{<relref "projects" >}}#who-sees-your-projects-name) are hidden too.

A Sprint Admin can change it for the server or one channel in {{<slashembed name="settings server" >}} or {{<slashembed name="settings channel" >}}, on the server's settings page at [app.sprintobot.com](https://app.sprintobot.com), or by typing {{<atsprintoembed "settings todotext off" >}}. See [Settings]({{<relref "settings" >}}).

## See also

- [During the sprint]({{<relref "words" >}}): join, give your word count, and fix a count after the scoreboard
- [Projects]({{<relref "projects" >}}): a running total for each project, and project codes for your sprint counts
- [Goals]({{<relref "goals" >}}): set a goal for your writing, and see your progress
- [Sprint (all options)]({{<relref "sprint" >}}): every option for `/sprint`
