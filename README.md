# Gym WOD skill

A skill that lets an AI assistant plan your training and put it in your calendar. Every movement links to a page with a moving 3D figure on [gymwod.bottarga.uk](https://gymwod.bottarga.uk).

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

## How it works

The skill is small. Each time, your assistant loads the current steps and the lists of more than 800 movements from the Gym WOD website, so it never plans from an old list and never makes up a movement. The pages it opens have nothing about you in them.

## Your progress

On the website you can save what you did with "Done today". A personal code of 6 letters and digits keeps that history together, without an account. This copy of the skill has no code in it. To get one, use "Copy skill" on [gymwod.bottarga.uk](https://gymwod.bottarga.uk), or give your assistant a code you already have.

## Languages

The website and the names of movements are in English, Spanish, Portuguese, Turkish and Chinese. The assistant answers in your language.

Gym WOD isn't medical advice. Stop if something hurts.
