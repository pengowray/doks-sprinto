---
title : "Focus Lounge"
description: "Open the Focus Lounge in Discord to start a sprint, join it, log your word count and see the countdown"
lead: "The Focus Lounge is a panel inside Discord that shows the sprint's countdown and has buttons to start a sprint, join it and log your word count."
weight: 33
url: "docs/focus-lounge"
keywords: ["focus lounge", "lounge", "timer", "countdown", "chatter", "rooms", "clean up the results"]
---

The Focus Lounge is a panel inside Discord that shows the sprint's countdown and has buttons to start a sprint, join it and log your word count. It also has your projects, goals and settings.

## Open the Focus Lounge {#open}

{{<slash name="lounge" >}}

Type `/lounge` in a server channel to open the Focus Lounge for that channel. It works on phones and computers, in every server that has Sprinto. Sprinto has no setting that an admin must turn on first. `/lounge` isn't available in direct messages.

The Focus Lounge and the channel share the same sprint. Someone who types `/join` in the channel and someone who presses **Join** in the Focus Lounge are in the same sprint and on the same scoreboard.

On a phone, the Focus Lounge fills the screen. Your phone's back gesture shrinks the whole Focus Lounge to a small window, so don't use it to close a popup. Press **Back** at the bottom of the popup, or the button at the top, such as **Close**.

## Start a sprint {#start}

When the channel has no sprint, the Focus Lounge opens on the start screen. To start a sprint with the channel's usual settings, press **Start in #writing-sprints** (the button shows your channel's name).

To change the sprint before you start it:

- Pick a ready-made sprint from the drop-down at the top, such as **25 min, in 5**. **Last sprint in this channel** is the same as typing `/sprint again`.
- Press a part of the circle: **Starts** for when writing starts, the length in the middle, or **Time's up** for how long people have to post word counts, and how long they can [change a count after the sprint](#late).
- Open **Other options** to set the number of rounds or turn pings on or off. The **Additional options** box takes the same options as {{<slashembed name="sprint" >}}, such as `until :30` or `roll 3d6`: see [Sprint (all options)]({{<relref "sprint" >}}).

Starting a sprint doesn't join you to it. To join as you start it, open **Join my sprint too…** under the start button and turn on **Join my sprint**. You can also join after you start the sprint, like everyone else.

If the server limits who can use `/sprint` and `/join`, or which [channels sprints can run in]({{<relref "whitelist" >}}), the same limits apply in the Focus Lounge.

## Join a sprint {#join}

To join the channel's sprint, pick one of these on the join card, then press **Join**:

| Choice | What it does |
| --- | --- |
| **Writing** | Join with a word count that isn't recorded in a project |
| **To-dos** | Join with things to do and no word count: see [To-dos]({{<relref "todos" >}}) |
| **Project** | Record your count for one of your [projects]({{<relref "projects" >}}), or for a part of it. You see this choice only if you have a project. |

The number in the box is your starting count: how many words your document has now. For **Writing**, the box opens on your last count. For **Project**, it opens on the total for the project or part you picked, if that has a count yet. If the box doesn't match your document, type the document's word count, or press **×** to set the box to 0. For **Project**, if you've changed the number, **×** first puts back the project's total. Press it again for 0.

If you start every sprint at 0, choose **Writing**, set the box to 0 and tick **Start at 0 every time**.

### If your starting count differs from the project's total {#project-difference}

For example, your project's total is 10,000 words and your document now has 10,200. When you type 10,200, a strip above the box shows the previous count and what will happen to the 200-word difference. The difference can be counted in the project's total or left out. The Focus Lounge picks the likelier choice, and you can change it in the drop-down:

| The drop-down says | What happens to the project's total |
| --- | --- |
| **Between sprints (written)** | Your count is higher, and the extra words are added to the total. |
| **Between sprints (deleted)** | Your count is lower, and the missing words are taken off the total. |
| **Not continuing (fresh document)**, **Same as your last sprint** or **Add only this sprint's words** | The difference is left out. Only the new words you write in this sprint are added to the total. |
| **Set the count to 0** | You see this if the box is 0. The project's total becomes 0. |

If the project's total has changed since your last sprint on the project, the drop-down says "Since last update" in place of "Between sprints".

## Log your word count {#log}

During the sprint, type your document's new total beside **Total** and press **Log count**. If you know how many more words you wrote, press **+** beside **New this sprint**, type that number, and press **Log count**. If your starting count is 0, there's no **New this sprint** row: type your count beside **Total**.

If the number would take words off a count you've already logged, a line under the button says so, such as "Delete 140 words."

You can log your count as many times as you like. After each press, a notice appears with an **Undo** button.

Until writing starts, you can still change your starting count: type the new number beside **Starting at** and press **Set my starting count**.

**Mark me done** sends the number in the box as your final count, so the scoreboard doesn't wait for you at the end. If you haven't typed or logged a count, it marks you done without one. In a [chain]({{<relref "chains" >}}), it marks you done for this round only. To leave later rounds as well, press **Leave the next round** or **Leave every future round** under the sprint.

If you have to-dos, each to-do has its own tab, where you answer **Not this time**, **Underway**, **Got somewhere** or **Done**. The **+** tab adds another to-do.

**More actions**, in the corner of the card, has less common actions, such as changing your starting count without changing your total, leaving the sprint, and cancelling the sprint for everyone. Cancelling works [the same way as `/cancel`]({{<relref "words" >}}#cancel): the sprint ends at once, or a vote starts, and the Focus Lounge says which before anything happens.

## When time's up {#times-up}

Type your document's new total and press **Log count**. If you already logged a count during the sprint, a line under **Log count** shows that count, such as "Keep 1,240 total". If that's still your total, press **Log count** to confirm it.

If you have to-dos, say how each one went on its tab. If you joined with only to-dos, answering all of them marks you done.

A row of icons under the countdown shows whose counts are in: one icon for each person in the sprint, with yours first, and one for each pet. An icon gets a tick when that person logs or confirms a count after time's up, or is marked done. A count logged only during the sprint doesn't give a tick. Pets get their ticks by themselves in the first few seconds. People who joined only to watch have no icon.

### Change a count after the sprint {#late}

When the results are in, the Focus Lounge shows the scoreboard to everyone who was in the sprint, until late edits close or another sprint starts. Under it is a link such as **Change count (9 min left)**, or **Log count (9 min left)** if you didn't give a count. You can change your to-do answers there too. Sprinto then edits the scoreboard in the channel to match.

Late edits close at the same time as for [`/late`]({{<relref "words" >}}#i-forgot-to-report): by default, 10 minutes after time's up or 5 minutes after word counts are due, whichever is later. After that, you can still see the scoreboard by pressing its "Scoreboard posted" line in [Chatter](#chatter).

Between the rounds of a chain, the Focus Lounge shows the break and not the scoreboard. To change the last round's count, use {{<slashembed name="late" >}} in the channel.

On the results, **Start again** repeats the channel's last sprint and joins you to it. **Close** opens the start screen.

## The timer {#timer}

During writing time, which the Focus Lounge calls Focus time, the countdown is drawn as a kitchen timer. Click or tap the drawing to switch to a clock face, which shows the time of day, with faint hands pointing to the time that Focus time ends. Click or tap the time left to dim it or brighten it.

To choose the two drawings, open **Your settings** (the cog) and go to the **Timer** tab:

| Setting | Choices |
| --- | --- |
| **Shown during Focus time** | Kitchen timer (default), Ring |
| **Click or tap the timer to switch to** | Clock face (default), Hourglass |
| **Thickness of the time left** | Regular, Medium (default), Bold |

Your choices change only your own timer. The two drawings are for Focus time only: the join window and breaks always have a digital countdown, and time's up always has an hourglass.

### Small and short windows {#small-window}

When Discord shrinks the Focus Lounge to its small floating window, the window shows only the countdown and the name of the current phase, such as Focus time. When somebody else joins or gives a count, the new line from [Chatter](#chatter) appears over the countdown for 6 seconds. To see the rest of the Focus Lounge, make the window larger.

In a short window, such as with Discord's chat open beside the Focus Lounge, the layout changes so that **Join** and **Log count** stay in view.

## What the channel sees {#channel}

| In the Focus Lounge, you | In the channel |
| --- | --- |
| Press **Join** | Sprinto posts a message, such as "@Alex has joined with 1,000 starting words." The message doesn't ping anyone. |
| Start a sprint with **Join my sprint** on | The sprint announcement names you. There's no separate join message. |
| Change your note, or join again with a different count, before writing starts | Sprinto edits your join message. |
| Log a count, mark yourself done or leave the sprint | Sprinto posts no message. The participants list and the scoreboard show the change. |

To add a note to your join message, press the message shown on the join card under "Shown in #writing-sprints as:" and type the note. Sprinto adds the note in brackets. A note can be up to 150 characters. To change the note before writing starts, open [Chatter](#chatter), press your own join line, edit the note and press **Save**.

### Chatter {#chatter}

Chatter is the bar at the bottom of the Focus Lounge. It lists what has happened in the channel's sprints, such as who joined, word counts and scoreboards. It doesn't show the channel's other messages, and you can't type in it. Press the bar to open it, or drag its top edge to resize it.

- To post one of your own lines in the channel, such as a word count, press the line, add a note if you like, and press **Post**. You can post lines from the newest sprint for up to 12 hours. A line about reaching a goal can't be posted.
- To see an earlier scoreboard, press its "Scoreboard posted" line.

## Other channels {#rooms}

To see sprints in other channels, press the server and channel name at the top left. This opens **Rooms**, which lists the channels you've pinned, sprints running now, and recent channels. Press a channel's star to pin the channel.

Rooms lists only channels that you can see in Discord. To add channels from your other servers:

1. In **Find my other servers**, press **Let Sprinto see my server list**.
2. Close the Focus Lounge, then open it again on the same device.
3. When Discord asks, choose **Authorize**.

Sprinto saves only the IDs of your servers that also have Sprinto. To turn **Find my other servers** off and delete the list, open the **Privacy** tab of **Your settings** and press **Delete Sprinto's copy**.

Another channel opens as **View only**. To join a sprint or log a count there, open the Focus Lounge from that channel.

## Your settings {#settings}

Press the cog to open **Your settings**. Your settings apply in every server, and most of them are also at [app.sprintobot.com](https://app.sprintobot.com).

| Tab | What it's for |
| --- | --- |
| **Timezone** | Your time zone, the day your week starts on, and which day a sprint counts for, such as when you write past midnight |
| **Sprint times** | The days and hours when you want sprint pings |
| **Notifications** | How many of a sprint's last [chimes]({{<relref "sprint" >}}#chimes) mention you, from 0 (off) to 5 |
| **Companion** | The [pet]({{<relref "emojipet" >}}) who sprints with you |
| **Colors** | Light or dark background colours for the Focus Lounge and the website. The default is **Match your device**. |
| **Timer** | How the countdown is drawn: see [The timer](#timer) |
| **Privacy** | Whether Sprinto keeps a list of your servers |
| **Advanced** | Whether [project codes]({{<relref "projects" >}}#project-codes) are shown beside names, and whether a project's part can have parts of its own |

## Notices {#notices}

A dot on **Menu** means you have an unread notice, such as one about a pet you've been given. To read it, open **Menu** and choose **Notices**.

## Clean up the results {#clean-up-the-results}

{{<tag-admin>}}

A Sprint Admin can hide a writer's to-do names, a pet's name or the quote on a scoreboard that's already posted:

1. Type {{<slashembed name="lounge" >}} in the scoreboard's channel.
2. Open the Chatter bar at the bottom of the Focus Lounge, then press the "Scoreboard posted" line.
3. Under the scoreboard, press **Clean up the results**. Only Sprint Admins see this link.
4. Press an outlined row, or the quote. To undo it, press it again.
5. Press **Done**.

| You press | What changes on the scoreboard |
| --- | --- |
| A writer's row | Each of their to-do names becomes "Task" |
| A pet's row | The pet's name becomes "Emoji pet" |
| The quote | The quote is removed, and Sprinto doesn't use it again in this server |

Each press is saved at once, and Sprinto edits the scoreboard in the channel. You can't change word counts or people's names here.

You can clean up a scoreboard for as long as it's listed in Chatter: up to 14 days, or less in a busy channel. For a chain, you can open only the last round's scoreboard.

## If something goes wrong {#problems}

For most problems, close the Focus Lounge and open it again with {{<slashembed name="lounge" >}}. The sprint continues while the Focus Lounge is closed, and you can still give your count in the channel with {{<slashembed name="words" >}}.

If the Focus Lounge says "Connection interrupted, retrying…", wait for it to reconnect.

Discord sometimes reloads the Focus Lounge, for example when you move it to its own window. If you were setting up a sprint or had typed a count, the Focus Lounge keeps what you entered for 30 minutes and puts it back, with a notice such as "Restored the count you typed. It isn't logged yet." Press **Log count** to log the restored count, or **Discard** in the notice to remove it.

## See also

- [During the sprint]({{<relref "words" >}}): join, give your word count, and fix a count after the scoreboard
- [To-dos]({{<relref "todos" >}}): join a sprint with something you're doing that isn't a word count
- [Projects]({{<relref "projects" >}}): a running total for each project, and project codes for your sprint counts
- [Settings]({{<relref "settings" >}}): the `/settings` command, for your own settings, channels and servers
