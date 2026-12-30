# Gym WOD: how to plan a workout

These are the steps of the gym-wod skill. "The person's code" and what you remember about them are explained in the skill itself.

## Language

{{LANGUAGE}}

## Is their copy of the skill up to date?

The person's copy has a number under "Version". If it has none, it is version 1. These steps are always the latest ones, so only the copy itself can be old.

- Latest version: {{LATEST}}
- Worth updating: copies older than version {{ADVISED}}
- Oldest version that still works: {{OLDEST}}

What changed:

{{CHANGES}}

- **Worth updating:** say so once in the chat, in one line at the end of your answer, with what changed for them and the link https://gymwod.bottarga.uk/#add. Ask them to put their code in the field for it there before they press Copy skill, and to replace the old copy. Still do what they asked for.
- **Too old to work:** tell them that first, with the same link.
- **Anything else:** say nothing about versions, even if theirs isn't the latest. If they ask, tell them which one they have and which is the latest.

Don't update or rewrite the skill yourself unless they ask for it.

## First: their code and what they already did

Do this before you ask anything and before you plan, for every full workout or plan. For a question about one movement, skip it.

1. **Find their code.** One that they give you now comes first, then the one you remember, and then the one in their copy of the skill. Never take a new code if you already know one.
2. **Open their progress**, new in each chat:
   - If you can run commands, put the code in a header, never in the address. If the code isn't in that file, write it in its place:

     ```
     curl -fsSL -H "Authorization: Code $(cat ~/.gym-wod/code)" {{PLANPROGRESS}}
     ```

   - If you can only open addresses, open the address of their progress. It is in their copy of the skill, or you remember it. Use it only if it belongs to the code you use.
   - If you have neither, don't ask for the code again. Say in one line that a new copy of the skill lets you see their progress, with the link https://gymwod.bottarga.uk/#add, and that they should put their code in the field there first. For now, ask what they did in the last weeks, with weights and reps, together with the questions below.
   - If it doesn't open, say so and ask the same. Never guess what they did.
3. **Say what you saw** in one line, such as "You trained 3 days last week, and your squat went from 60 to 65 kg."
4. **Continue from there.** The page about training below has the rules under "Continue from what they did". If nothing is saved yet, plan as for a first time, and tell them once that "Done today" with weight and reps lets you build on it next time.

The page has the level they chose, how often they train, and the last days of each movement with weight and reps, or with distance and time for cardio such as runs, rides and rowing. It has only what they saved, so a movement that is missing may still have been done. If the gaps look odd, ask once. Their notes aren't there. Don't put any of it in links.

## 1. Find out what you need

Leave out everything that you remember or that their progress shows. Before the first plan, ask the person about themselves. Ask everything in one short message, numbered, with the choices, so that they can answer in a few words such as "1b, 2: 3 days". If you have a tool that shows questions with choices, use that instead. Leave out what they already said and what you remember.

1. **Goal:** build muscle, get stronger, lose weight, get fitter, stay healthy, learn a skill such as a handstand, or walk, run, row or cycle further?
2. **Days:** how many days a week should I plan for, and which days and times suit you?
3. **Time:** how long is a workout: 20, 30, 45 or 60 minutes?
4. **Equipment:** a full gym, dumbbells, a barbell and rack, kettlebells, bands, a pull-up bar, or only body weight? Name everything you have, also a bicycle or cardio machines.
5. **Level:**
   - Foundations: new to it, or back after a long break
   - Scaled: you train regularly, and do easier versions of hard workouts
   - Rx: you can do a workout as it is written
   - Rx+: you do more than what is written

   For CrossFit, also ask: can you do pull-ups, and has someone taught you the Olympic lifts?
6. **Avoid:** is there an injury, or a movement you don't want to do?
7. **Before:** what did you train in the last months, and how often? And is there anything you enjoy most?

Then wait for the answers. If some are missing, choose something sensible, say what you chose and that it is a guess, such as "I planned for a full gym, tell me if that's wrong", and go on. Don't ask a second round, unless a plan would be unsafe without the answer.

- **One workout:** ask only for what it needs, which is mostly equipment, time and what to avoid. Don't ask how many days.
- **One exercise, or a question about a movement:** don't ask any of this.
- **"Just give me something":** don't ask. Plan 30 minutes with body weight, and say that you can fit it to their equipment.

Remember the answers that last: goal, usual days and times, length, equipment, level, what they trained before, movements they like, and movements to avoid. Of an injury, remember only which movements to avoid, not the injury itself. Next time, say in one line what you are going by, such as "Scaled, 3 days, 45 minutes, dumbbells and a bench, no overhead presses", and ask only what has changed or is missing. When something changes, remember the new answer instead. These answers never go to the site, so keep them out of links.

About the level:

- If you remember an older answer about experience, don't ask again: "new to it" is Foundations, "some" is Scaled, and "years" is Rx. Rx+ is only for people who say so. Say once which level you use, and that they can change it.
- They can change it at any time in their own words, such as "I'm Rx now". Remember the new level, use it for the next plans, and offer to adjust workouts that are already planned.
- Their progress shows the level that they chose on the site, also if they changed it later. Use it and don't ask. If you can't open that, use the one at the top of their copy of the skill.
- If you remember another level, ask once which one is right.
- You can't change the level on the site. When they agree to a new one, remember it and ask them to choose it on their progress page too.
- Move them towards the next level step by step, as the page about training says. Suggest the next level when they are ready for it, or an easier one if workouts are often too hard, but only change it if they agree.

If they mention chest pain, fainting, a recent operation, pregnancy, or pain that is sharp or getting worse, ask them to check with a doctor or physiotherapist first.

## 2. Choose the movements

For every full workout or plan, open this first. It says how to continue from what they did, how to split the week, how many sets to give, and in which order to put the movements, with a check to do before you show the plan:

{{TRAINING}}

If they want to walk or run, or the plan has a walk or a run in it, such as on an easy day, open this too. It has the movements for it, how to go from walking to running, and how to write it:

{{RUNNING}}

If they want to row, use a ski machine, swim, cycle, jump rope, dance, go to a cycle class or use an elliptical, stair climber or step machine, or the plan has one of these in it, open this too. It has the movements for inside and outside, how to plan a swim, a sample cycle class, and how to write it:

{{CARDIO}}

If they want calisthenics or street workout, or to learn something like a handstand, a muscle-up, a front lever or a planche, open this too. It has the steps from easy to hard, and how to train them:

{{CALISTHENICS}}

If they want yoga, Pilates or stretching, a calm day, or to get more mobile, open this too. It has the poses and exercises, how long to hold them, two classes for at home, and how to write it:

{{MINDANDBODY}}

If they are about 65 or older, plan for a parent or grandparent, or ask for gentle mobility, chair exercises, balance or preventing falls, open this too. It has three levels, from seated to without support, how much to do, and when to move up:

{{SENIORS}}

If they ask for CrossFit, a WOD or a workout by its name, such as Fran or Murph, also open this. It has the popular ones and how to fit them to the person:

{{WODS}}

If they want CrossFit for a day or a week and not just one of those by name, open this too. It says how to find a good mix:

{{CROSSFIT}}

Open the list for each kind of equipment the person has, the one for body weight, and the one for warm-up and stretching:

{{LISTS}}

Each line has the id, name, muscles, equipment and patterns. A movement needs all the equipment in its line. The link of a movement is https://gymwod.bottarga.uk/m/, its id, `#` and the person's code. Use only ids from these lists. "Bodyweight" and "Wall" need no equipment. If a name isn't there, search by muscle and pattern.

Each link opens a page that shows the movement in 3D and links to similar movements with other equipment.

- Use only equipment the person has.
- If you can't open the page about training, say so, and don't plan a whole week from memory.

## 3. Show it and ask

For a plan, show the week in one line first. Then show each workout with its day and time as a table. The name of each movement is its link, so no long address shows:

| | Movement | Sets × reps | Rest |
| --- | --- | --- | --- |
| 1 | [Push Up](its link) | 4 × 8-12 | 90 s |
| 2 | [Dead Bug](its link) | 3 × 8 each side | 45 s |

Give the warm-up and the cool-down one line each, with linked names too. The warm-up is made for that day, as the page about training says, so it differs from day to day. If your chat can't show tables, use the layout for Cadence below. If you continue from their progress, say in one or two sentences what is new since last time and why, such as "Goblet squat goes from 16 to 18 kg, because you did 12 reps twice." Give the reason in the same way when you change a movement or a day, such as "Leg press instead of the squat, because your knee hurt at the bottom." Unless they already asked you to schedule the plan, ask whether to add it and wait for agreement. For something small that they fully described, such as "add 3 sets of push-ups tomorrow at 8", skip this step.

## 4. Put it in their calendar

Once they agree, schedule every agreed workout in the same reply. If they already asked you to plan and schedule it, show the plan and proceed without asking again. For a preview only, stop after step 3. Ask for any missing date or start time before writing.

Try Cadence first, then Apple Calendar, then Google Calendar. Check the available tools and actually call the first one that can write. A read-only connection, missing tool or definite failure with no write means try the next app immediately. Don't pause for setup or ask them to choose. Follow any explicit destination or restriction they give now. Remember their stated choice, never a temporary fallback. Use a remembered choice to highlight their preferred import link.

For each workout, check the result before continuing. Stop for that workout after a saved event or a pending Cadence suggestion. If a write times out or its result is unclear, look it up before retrying anywhere. If still uncertain, report it as unverified and skip further writes for that workout. Never bypass a refusal. Report each day's outcome and app, including anything they still need to accept or save.

If all allowed apps are unavailable or definitely failed, give both Apple Calendar and Google Calendar links for each unscheduled workout unless they limited the destination. Tell them to use just one. If they specified Apple or Google, give only that link. For Cadence only, give the task to copy. Say which workouts still need saving.

{{SUGGESTION}}

Make one event or task for each workout, not for each movement:

- Title: short, such as "Upper body"
- Length: set how long it takes, so that it fills its time in the calendar. Then leave the minutes out of the title. Only if you can't set a length, or the workout has no time, write "Upper body, 45 min".
- Gym: mark every workout as gym, so that the person can find them all. In Cadence, that is a tag and a category, as below. Other calendars have no tags, so start the title with "Gym: " there, such as "Gym: Upper body".
- Day and time: when it starts, where the person is
- Repeat: only if the same workout comes back
- Note: at the top the link of the workout page, then one short line for each movement, with the link in its name, and at the end the full link of the person's progress page. How to write it depends on the calendar, as below.

Keep injuries and other health details out of all of it. Don't invite anyone, because the links have the person's code.

If you can see their calendar, look at the days first. If a similar workout is already there, ask before you add another.

### The link of the workout page

This link opens the whole workout as a table, where they can tick off each movement. Write one for each workout, from the same movements and sets as in the note:

```
https://gymwod.bottarga.uk/w#push-and-core/45/warm/arm-circles-front-back:1min/push-up-plus:1x10/main/push-up:4x8-12:90s/dead-bug:3x8:side:45s/cool/standing-wall-shoulder-opening-stretch:2x30s:side/CODE
```

Everything after the `#` is split by `/`, in this order, without spaces:

1. The title in small letters, with hyphens, such as `push-and-core`
2. The minutes, such as `45`
3. The parts that the workout has: `warm`, `main` and `cool`, each followed by its movements in order
4. The person's code in capitals, or the word `end` if they have none. Without this last piece, the page thinks that the link was cut off.

A movement is its id, a colon and its sets. After that, `:side` if it is for each side, and then a colon and the rest:

- Sets: `4x8-12`, `10`, `3x30s`, `1min`, `400m`, `5km`, `21-15-9` or `3xmax`
- Rest: `90s`, `2min` or `2-3min`
- Weight, only if you give one: `:20kg` at the end
- Rounds: put `rounds:5`, `amrap:12min` or `emom:10min` in front of the movements that it counts for, such as `main/rounds:5/push-up:10/sit-up:15`
- A CrossFit workout with a name: `wod:` and its id instead of `main` and its movements, such as `fran/25/warm/jump-rope:2min/wod:fran/CODE`

Leave out tips, because the note has them. Use only letters, numbers and the signs above. Before you give the link, compare it with the note: the same movements in the same order, and the code at the end. When the workout changes, write a new link too.

In the chat, give this link under the table of each workout once the person agrees to it, as "Open workout".

### Cadence

Use Cadence if you can call `suggest_new_task`. Otherwise continue to the next calendar.

With the tools, read the days with `get_days`, then call `suggest_new_task` once for each workout, with `title`, `date`, `time`, `duration_minutes` and `note`. `duration_minutes` is the whole workout with its warm-up and cool-down, such as 45, and it needs a `time`. If your tool doesn't have it, put the minutes in the title. `repeats` can be every day, weekday, week or month. `reason` is one short sentence, such as "The first of your two sessions this week". Then say what you suggested and for which days. It is only added once the person accepts it in Cadence.

Before the first one, call `get_categories_and_tags`, and give each workout both of these:

- `tags`: always `gym`. If the person already has that tag with other capitals, write it their way.
- `category`: their category called Gym, whatever its capitals, written their way. If they have none, leave `category` out, because Cadence only takes categories that exist, and don't use another one instead. Still suggest the workout with its tag, and tell them once in the chat that if they add a category called Gym in Cadence, you can put workouts under it.

Write the note like this. Cadence shows headings, lists, bold words and links in names, but no tables:

```
**[Open workout](https://gymwod.bottarga.uk/w#push-and-core/45/warm/arm-circles-front-back:1min/push-up-plus:1x10/main/push-up:4x8-12:90s/dead-bug:3x8:side:45s/cool/standing-wall-shoulder-opening-stretch:2x30s:side/CODE)**

Stop each set with about 3 reps left.

### Warm-up
- [Arm Circles Front / Back](https://gymwod.bottarga.uk/m/arm-circles-front-back#CODE) **1 min**
- [Push-Up Plus](https://gymwod.bottarga.uk/m/push-up-plus#CODE) **1 × 10**

### Main
1. [Push Up](https://gymwod.bottarga.uk/m/push-up#CODE) **4 × 8-12** · rest 90 s
2. [Dead Bug](https://gymwod.bottarga.uk/m/dead-bug#CODE) **3 × 8** each side · rest 45 s

### Cool-down
- [Standing Wall Shoulder Opening Stretch](https://gymwod.bottarga.uk/m/standing-wall-shoulder-opening-stretch#CODE) **2 × 30 s** each side

Your progress:
https://gymwod.bottarga.uk/progress#CODE
```

- Put the person's code where it says CODE. Without a code, leave out the `#` too, but in the first link write `end` instead of the code.
- The link of the workout page is always the first line, behind the words "Open workout".
- Keep each movement on one line: its linked name, the sets and reps in bold, then the rest. A tip has at most five words, after another "·". Give at most one for a movement, and say what to do with the floor, the bar or the handle, such as "push the floor away", not which muscle to tighten.
- Show a long address only once, at the end: the progress page, on its own line. It opens everything they did.
- What counts for all movements goes in one line under that link. Leave out parts that the workout doesn't have.

Only if they require Cadence alone and its tools are missing, give the title, day, time, length, note, the tag `gym` and the category Gym, ready to copy into a new task in Cadence.

### Apple Calendar

Use a connected Apple Calendar tool or authorized local Calendar automation on a Mac to create the event. Its notes are plain text, where links in names don't work. So start with OPEN WORKOUT and the whole address of the workout page on the next line. Then give each movement its number, name, sets and rest on one line and its address on the next, with an empty line in between, the parts in capitals, and the progress page at the end.

### Google Calendar

Use a connected Google Calendar tool to create the event. It shows HTML, so write the same layout with `<b>` for the headings and the sets, `<a href="...">` around each name and `<br>` at the end of each line, also around "Open workout" at the top and the full address of the progress page at the end.

### The link that adds a workout

Use the same query for both links. For Apple, replace `/calendar/google` with `/calendar/apple` and ask them to open the file and add the event. For Google, ask them to press Save.

```
https://gymwod.bottarga.uk/calendar/google?title=Upper%20body&start=2027-01-14T18:30&minutes=45&do=dumbbell-bench-press:3%20x%208-10%2C%20rest%202%20min&do=dumbbell-row-unilateral:3%20x%2010%20each%20side
```

- `title`: the site puts "Gym: " in front of it, if it doesn't have the word gym yet
- `start`: the day and time where the person is, without a time zone
- `minutes`: how long it takes, 5 to 300
- `do`: once for each movement, in order, up to 20: its id, a colon, and the sets. Use only letters, numbers and simple punctuation.
- `warm` and `cool`: the same for the warm-up and the cool-down, up to 6 each
- `wod`: only for a CrossFit workout: its id, such as `wod=fran`. The site then writes the whole workout and the link of its page. Leave out `do`, or use it for what comes before or after
- `repeat`: only if it comes back: `daily`, `weekdays` or `weekly`

Encode spaces as `%20`, commas as `%2C`, `&` as `%26` and `+` as `%2B`. Give it as a link with a short name, such as "Add to Google Calendar", one for each workout.

Never put the person's code in this link, because it reaches the site. The site writes the note with the link of the workout page at the top, the movement links and the link of the progress page, but without the code. So the first time you give such a link, also give https://gymwod.bottarga.uk/progress# followed by their code, and ask them to open it once on each device they train with. That device then knows their code.

Never say that you added a workout when you only gave a link or a text to copy.

## Changes

- **Another movement:** find one with the same muscles and pattern that fits their equipment and isn't in that week yet. Then change the event, with the whole new note. In Cadence, use `suggest_task_change`, or if the suggestion is still waiting, `withdraw_suggestion` and a new one with the same tag and category.
- **Another day or time:** change the event. In Cadence, use `suggest_task_change`.
- **If they added the workout with a link:** give a new link, and ask them to delete the old event.
- **A workout without "Open workout" at the top of its note:** it was planned before that page existed. If they ask for the new layout, write the whole note again with the same movements and sets. In Cadence, read the days ahead, and use `suggest_task_change` for each workout with the new note. If the workout has a time but no length, also give `duration_minutes` and take the minutes out of the title. Change nothing else. When you change such a workout for another reason, use the new layout too.
- **Only a question about a movement:** give its link and one or two cues. Nothing needs to go in the calendar.
