<p align="center">
  <a href="https://gymwod.bottarga.uk"><img src="assets/logo.svg" width="96" height="96" alt="Gym WOD logo"></a>
</p>

<h1 align="center">Gym WOD skill</h1>

<p align="center">
  <a href="https://gymwod.bottarga.uk"><b>gymwod.bottarga.uk</b></a>
</p>

A skill that lets an AI assistant plan your training and put it in your calendar: [Cadence](https://cadence.bottarga.uk), Apple Calendar or Google Calendar. Every movement links to a page with a moving 3D figure on [gymwod.bottarga.uk](https://gymwod.bottarga.uk).

It plans:

- Strength workouts for the gym or home: dumbbells, barbell, kettlebell, machines, cables, bands or body weight
- A week or a programme of training, at your level
- Calisthenics, from the first pull-up to levers and handstands
- CrossFit workouts, such as Cindy or Fran, with easier versions
- Running, from walking to 5 km, and other cardio: rowing, cycling, swimming, walking
- Yoga, Pilates, stretching and warm-ups
- Gentle mobility for seniors

## Install

```bash
npx skills add bottarga-uk/gym-wod-skill
```

This works with Claude Code, Codex, Cursor, Gemini CLI and other assistants that read skills. Or copy [`skills/gym-wod/SKILL.md`](skills/gym-wod/SKILL.md) into your assistant's skills folder, such as `~/.claude/skills/gym-wod/SKILL.md`.

Then ask for something like:

- "Plan a 30 minute dumbbell workout for today"
- "A week of training, three days, at home without equipment"
- "A push, pull, legs split for the gym, and put it in my calendar"
- "From walking to running 5 km in eight weeks"
- "Do Cindy with me, but easier"
- "Swap the barbell squat for something without a rack"

## Into your calendar

When you agree on a workout, the assistant puts it in the calendar app you use, with the day, the time, how long it takes, and a note with the sets and a 3D link for each movement. By default it tries Cadence first, then Apple Calendar, then Google Calendar. If none can write, it gives you both calendar links. Use just one to avoid duplicates.

- **[Cadence](https://cadence.bottarga.uk)**, a week planner for iPhone, iPad and Mac. It shows your tasks next to your Apple Calendar, Reminders and Google Calendar, so a workout lands in a week that shows what each day really holds. Connect Cadence to your assistant, and it reads your days and suggests each workout as a task, tagged `gym`, also one that repeats every week. Nothing changes until you accept the suggestion in Cadence. Later it can move a workout to another day, or swap a movement in it, in the same way.
- **Apple Calendar**: a connected calendar tool or a link that opens the workout as a calendar event. Most other calendar apps can open it too.
- **Google Calendar**: through the Google Calendar connection of your assistant, or else a link that adds the event.

## How it works

The skill is small. Each time, your assistant loads the current steps and the lists of more than 800 movements from the Gym WOD website, so it never plans from an old list and never makes up a movement. The pages it opens have nothing about you in them.

## Your progress

On the website you can save what you did with "Done today". A personal code of 6 letters and digits keeps that history together, without an account. This copy of the skill has no code in it. To get one, use "Copy skill" on [gymwod.bottarga.uk](https://gymwod.bottarga.uk), or give your assistant a code you already have.

## For the website

The Gym WOD website gives out `skills/gym-wod/SKILL.md` with "Copy skill". The parts between marks such as `<!--CODE-->` and `<!--/CODE-->` are what it changes for each person and assistant: their code, the address of their progress, and how their assistant remembers things. What stands between the marks here is for a copy without a code. Assistants don't mind the marks.

The folder [`guides`](guides) has the steps that the skill loads from the website each time: how to plan and put a workout in a calendar (`guide.md`), how to design a week (`training.md`), and the guides for running, cardio, calisthenics, CrossFit, yoga and Pilates, and seniors. They are here so that anyone can read what an assistant is told. The website fills in the places such as `{{TRAINING}}` with its addresses and its lists of movements, so an assistant reads them there, at the addresses in the skill, and not in this folder. `npx skills add` doesn't install them.

## Languages

The website and the names of movements are in English, Spanish, Portuguese, Turkish and Chinese. The assistant answers in your language.

Gym WOD isn't medical advice. Stop if something hurts.

## Licence

[MIT](LICENSE). It covers the files in this repository, not the Gym WOD name and logo, the website or its 3D files.
