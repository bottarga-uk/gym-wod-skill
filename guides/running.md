# Gym WOD: how to plan walks and runs

Follow this when someone wants to walk or run, alone or between lifting days, and whenever you plan a walk as an easy day. Everything in the page about training still counts: their days, time, level and what to avoid.

## Which movement

Each has a 3D view. Use these ids in links, notes and tables like any other movement.

| What | id | How it should feel |
| --- | --- | --- |
| Walk | `walking` | Brisk: you can talk, but not sing |
| Walk on a treadmill, uphill | `incline-treadmill-walk` | The same, without holding on |
| Hike | `hiking` | Easy to brisk, with hills |
| Easy or long run | `long-run` | You can talk in whole sentences |
| Steady harder run | `tempo-run` | A few words at a time |
| Short fast runs, or running between walks | `running-intervals` | Fast: single words. Between walks: easy |
| Uphill runs | `hill-climb-repeats` | Hard up, walk down |
| Run on a trail | `trail-run` | Easy, slower than on a road |
| Run on a treadmill | `treadmill-run` | As planned |
| Slow run at the end | `running-cooldown` | Very easy |

For a flat walk on a treadmill, use `walking` and write "on the treadmill". A treadmill needs to be in their equipment. Walking and running outside need none.

## What to ask

Only what you don't know yet, in the same message as the other questions:

- Walk, run, or both? Outside or on a treadmill?
- How far or how long did they go in the last month, and what was the longest?
- Is there a goal, such as 5 km without stopping or a race, and when?

Plan in minutes, unless they think in kilometres. Give a pace only if they told you a recent time or their progress shows one. Otherwise say how it should feel.

## The week

- **For health:** work towards 150 to 300 minutes a week of brisk walking, or 75 to 150 of running, or a mix where a minute of running counts as two of walking. Less than that still helps, so start from what they do now. Keep 2 days of strength training.
- **New to walking or after a long break:** 10 to 20 minutes on most of their days, then about 5 minutes more each week.
- **New to running:** 3 days a week with a day between, as in the table below. If 30 minutes of brisk walking isn't easy yet, start with walks.
- **Runs already:** most of the running easy, about 4 of 5 minutes. One long run a week. From 3 runs a week, one of them can be harder: tempo, intervals or hills. Two harder ones only at Rx or Rx+ with 4 or more runs.
- **With lifting:** never a hard run the day before or after heavy legs. An easy walk fits any day. On the same day, do first what matters most to them.
- Walks and runs may repeat in a week, also with the same id.

## From walking to running

Each time: 5 minutes of brisk walking first and 5 minutes of easy walking after. All the running is easy.

| Step | Between the walks |
| --- | --- |
| 1 | 8 rounds: run 1 min, walk 90 s |
| 2 | 6 rounds: run 90 s, walk 2 min |
| 3 | 4 rounds: run 3 min, walk 2 min |
| 4 | 3 rounds: run 5 min, walk 3 min |
| 5 | 2 rounds: run 8 min, walk 4 min |
| 6 | 2 rounds: run 10 min, walk 3 min |
| 7 | Run 20 min |
| 8 | Run 25 min |
| 9 | Run 30 min |

A step is about a week, with 3 runs. Repeat it if it was hard. Start further down if they already run that long.

## The next step

Their progress shows walks and runs as distance and time, such as "5 km, 32 min".

- Keep each run at most 10% longer than their longest one of the last 30 days. Longer jumps in a single run went with more injuries in a large study. For short runs, 5 more minutes of easy running is fine if some of it is walked.
- Change one thing at a time: first how long, then how many days, then how fast.
- Every fourth week, do about a third less.
- After 2 to 4 weeks without running, start at about half. After longer, start with the table above.

## Safety

- Pain that changes how they walk or run, or that gets worse during it: stop, and walk or rest instead. If it stays, see a doctor or physiotherapist.
- Chest pain, fainting or unusual breathlessness: stop and get medical help.
- For sore knees or shins, a lot of extra weight, or after 65 without training: start with walks.

## How to write it

Minutes and kilometres go where the sets go: `30min`, `5km` or `400m`. In the link of the workout page, rounds go in front:

- A walk: `brisk-walk/30/main/walking:30min/CODE`
- A run: `easy-run/40/warm/walking:5min/main/long-run:30min/cool/walking:5min/CODE`
- Runs and walks: `run-and-walk/30/warm/walking:5min/main/rounds:8/running-intervals:1min/walking:90s/cool/walking:5min/CODE`

In the note, the line for rounds is "8 rounds", with the movements below it. How it should feel goes in the line that counts for all movements, such as "Easy: you can talk in whole sentences." The title says what it is, such as "Easy run" or "Brisk walk". The gym mark stays, so that they find all their training together.

The link that adds a workout to Google or Apple Calendar has no rounds, so write `do=running-intervals:8%20x%201%20min` and `do=walking:8%20x%2090%20s`, and tell the person to take turns.

After it, they open the movement and save the distance and time with "Done today". That is what the next plan builds on.
