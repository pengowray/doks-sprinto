---
title : "Goals"
description: "Set a writing goal for a day, a month or a whole book, choose which sprints count toward it, and see your progress"
lead: "Set a writing goal, such as 50,000 words in November or 1,667 words a day, and see your progress."
weight: 35
url: "docs/goals"
keywords: ["goals", "goal", "target", "daily goal", "word goal", "streak", "days off", "pace", "Use a goal"]
---

A goal is an amount of writing to reach by a date, or every day, week or month. Sprinto counts your sprints toward your goals, so you don't enter your progress yourself. Sprinto names each goal from the choices you make, such as:

- 50,000 words in November
- 1,667 words a day
- Write every day
- Mars Trilogy at 200,000 words

You set goals on the Projects screen, at [app.sprintobot.com](https://app.sprintobot.com) or in the [Focus Lounge]({{<relref "focus-lounge" >}}). To sign in on the website, see [Set up your projects]({{<relref "projects" >}}#set-up-your-projects). There are no chat commands for goals.

## Add a goal

1. On the Projects screen, find **Goals** and press **Add a goal**. To make a goal for one project, open the project's page and press **Set a goal**.
2. Fill in the form. The goal's name at the top changes as you fill in the form, so you can check that it says what you mean.
3. Press **Add goal**.

| Field | What to choose |
| --- | --- |
| **Amount** | A number and a unit: words, pages, lines, minutes, chapters, scenes or sprints. For a goal that repeats, you can leave the number empty to count any amount of 1 or more. |
| **Repeat** | **Doesn't repeat**, **Every day**, **Every week** or **Every month** |
| **Show streaks** | For a goal that repeats: show how many days, weeks or months in a row you met the goal. |
| **Days off a week** | For an **Every day** goal with streaks: how many days you can miss each week without ending the streak, from 0 to 3. The default is 1. |
| **When** | The dates the goal covers, such as **All time**, **This month** or **Choose dates…**. A goal that repeats starts today and has no end. To pick other dates, press **Change**. |
| **What counts** | Which projects and sprints count toward the goal: see [What counts toward a goal](#what-counts) |

- An **All time** goal includes the sprints and records from before you made the goal. It includes a project's starting count only if **What counts** is **Chosen projects**. A goal for a month or for a set of dates counts from its first day.
- For a goal in chapters or scenes, mark the part complete in Projects when you finish it. Sprints don't count toward these goals.
- Weeks start on Monday. To start them on Sunday, open **Your settings** and change **Week starts on** on the **Timezone** tab.

## What counts toward a goal {#what-counts}

If you join sprints without choosing a project, such as with a plain `/join 1000`, choose **Everything you write**. A new goal starts with **All projects**, which doesn't count sprints you joined with no project.

| Choice | What it counts |
| --- | --- |
| **Everything you write** | Every project, and every sprint you joined with no project |
| **All projects** | Every project, but not sprints you joined with no project |
| **Chosen projects** | Only the projects you tick, with all their parts |

**Everything you write** and **All projects** include your archived projects. To count a sprint for a project, join with the project's code: see [Use a code in a sprint]({{<relref "projects" >}}#use-a-code-in-a-sprint).

### Sprints with no project

For an **Everything you write** goal in words, the goal's page shows how many words came from sprints with no project, such as "Includes 3,410 words from 12 sprints with no project." To see those sprints, press **Open Past sprints for these dates**.

- These sprints aren't counted: sprints you joined only to watch, sprints you left before the end, cancelled sprints, and sprints skipped on [Past sprints]({{<relref "projects" >}}#add-past-sprints).
- A sprint with 300 or more words a minute, or more than 100,000 words, counts as a sprint but adds 0 words. A number that high is usually a document's total typed as new words. To count the words of a sprint with 300 or more words a minute, include the sprint on Past sprints. A sprint with more than 100,000 words always adds 0 words.
- If you later add words from one of these sprints to a project, the words are counted once.

## See your progress

| Goal | What you see |
| --- | --- |
| With an end date | "12,400 of 50,000 words", then "on pace", "1,200 words behind pace" or "800 words ahead of pace" |
| Every day | "Today 312 of 500 words" |
| With streaks | "3 days in a row", or "12 days in a row, plus 1 day off" |
| Reached | "Reached 50,000 words on 28 Nov" |

On the website, your goals are also on the Home page. If you haven't met a repeating goal for a while, its progress line shows when you last met it, such as "Last met on 3 Nov". This happens after 14 days for a daily goal, 4 weeks for a weekly goal and 3 months for a monthly goal.

### Plan your words a day

A goal in words that has an end date and doesn't repeat has a planning card on its page. Choose how many words you plan to write, and the card shows the words a day, the writing time a day and the number of 15-minute sprints a day you need. **At this pace** starts at your usual pace in sprints from the last 3 months, or at 18 words a minute if you haven't done enough sprints. You can pick another pace. The card is only for planning: it doesn't change the goal.

## Work toward a goal in a sprint {#use-a-goal}

You can add a goal to a sprint as a [to-do]({{<relref "todos" >}}):

1. In the Focus Lounge, join the sprint.
2. Open the **+** tab and press **Use a goal** under the to-do box.
3. Pick a goal. The list has only the goals that this sprint counts toward. If you joined with no project, those are your **Everything you write** goals.

The to-do is named after the goal, such as "Reach 50,000 words", or "1,667 words today" for a daily goal. It counts as one of your 5 to-dos. The to-do is marked Done when a count you give, in Discord or in the Focus Lounge, reaches the goal. For a goal in minutes or sprints, answer the to-do yourself: the sprint is added to the goal only after it ends.

## Change or end a goal

To change a goal, press its name to open its page, then press the cog beside the name (**Edit goal**).

- If you change the amount of a goal that repeats, choose when the new amount applies: from today, so earlier days keep their results, or for every day since the goal started.
- If you change the unit or **Repeat** of a goal that repeats, and it already has a finished day, week or month, Sprinto saves your change as a new goal. The old goal ends and goes to **Past goals** with its results.
- To stop a goal that repeats, press **End goal**.
- **Past goals** has the goals that have ended, the ones you archived, and the ones whose projects are all archived. A goal you've reached stays in the main list until its end date.
- To remove a goal for good, press **Delete goal** at the bottom of **Edit goal**. An archived goal has **Delete** beside it in **Past goals**. Your word counts stay as they are.

To leave one sprint out of all your goals, open the sprint in [the project's log]({{<relref "projects" >}}#the-projects-log), go to the **Counting** tab and untick **Count this sprint toward goals**.

## See also

- [Projects]({{<relref "projects" >}}): a running total for each project, and project codes for your sprint counts
- [To-dos]({{<relref "todos" >}}): join a sprint with something you're doing that isn't a word count
- [Focus Lounge]({{<relref "focus-lounge" >}}): the panel inside Discord where you can add goals and use them in a sprint
