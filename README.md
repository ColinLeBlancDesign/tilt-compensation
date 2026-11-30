# Tilt Compensation

A phone lying nearly flat is seen at a steep angle, so everything on it is foreshortened: a round button reads as a squat oval. Tilt compensation reads the device's pitch and adds a pixel or two of height to components as the phone approaches horizontal, so round things keep looking round.

**Live demo (open on a phone):** https://tilt-button.vercel.app

By [Colin LeBlanc](https://colin.cv).

## Install the skill

`SKILL.md` is an agent skill for Claude Code. It teaches your coding agent the technique: the pitch levels, the hysteresis, how to stretch a component's contents and corner radii with it, and the iOS motion permission step.

```sh
mkdir -p ~/.claude/skills/tilt-compensation && curl -fsSL https://raw.githubusercontent.com/ColinLeBlancDesign/tilt-compensation/main/SKILL.md -o ~/.claude/skills/tilt-compensation/SKILL.md
```

Then ask your agent for tilt-aware components.

## What's here

| File | What it is |
| --- | --- |
| `SKILL.md` | The skill: rules, CSS and JavaScript for the technique |
| `index.html` | The demo page, a single static file with no build step |

## License

MIT
