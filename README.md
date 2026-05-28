# Comms Reflection

A Cowork / Claude Code plugin that reviews how your meetings and chat conversations actually went — and tells you the truth about it. Includes a scheduled daily review and an on-demand `/analyze-meeting` command.

## Install

This repo is also a Claude Code / Cowork **marketplace** — meaning you can install it directly from GitHub with two commands. From inside Claude Code or Cowork:

```
/plugin marketplace add katieamegginson/comms-reflection
/plugin install comms-reflection@katieamegginson-plugins
```

That's it. To update later, run `/plugin marketplace update katieamegginson-plugins`.

### Alternative: install as a `.plugin` file

Prefer the file-based install? Zip the repo into a `.plugin` file and double-click it:

```bash
cd path/to/comms-reflection && zip -r ../comms-reflection.plugin . -x "*.DS_Store" -x ".git/*"
```

## What it does

When the daily review runs (usually scheduled in the evening), the plugin:

1. Pulls your meeting notes from the day
2. Pulls your chat messages from the day
3. Looks for real patterns — what you did well, what landed poorly, what others did worth noting
4. Writes a short, direct reflection to a local folder

The goal isn't to make you feel good or bad. It's to build self-awareness about your interpersonal effectiveness at work by looking at what actually happened, with specific quotes.

## What's in here

| Component | Name | What it does |
|-----------|------|--------------|
| Skill | `daily-comms-reflection` | The full reflection workflow, including the writing style, the format, and the hard rules for what not to do |
| Command | `/analyze-meeting` | On-demand analysis of a specific meeting transcript — what each person did well or poorly, plus a team dynamics read. Usage: `/analyze-meeting <meeting name or rough description>` |

## Setup

This plugin works best when you have:

- A meeting notes tool connected (Granola, Otter, Fireflies, etc.) — see `CONNECTORS.md`
- A chat tool connected (Slack, Teams, etc.) — see `CONNECTORS.md`
- A local folder where reflections can be saved (the skill will ask you to pick one)

Optionally, set up a scheduled task to run the reflection automatically each evening.

## Customizing it for yourself

The skill is written generically — it refers to "the user" rather than naming a specific person. If you want it to feel more personal, edit `skills/daily-comms-reflection/SKILL.md` and:

- Replace generic references with your name where you like the more personal voice
- Add specific names of teammates or managers you want flagged (e.g., "messages where you're communicating up to [your manager]")
- Adjust the tone instructions to match how blunt or gentle you want the coach to be
- Add or remove sections from the daily note format

The "Known error patterns" section at the bottom of the skill is worth keeping intact — those rules exist because reflections without them tend to fabricate things or misattribute quotes.

## A note on the tone

This plugin is intentionally direct. If you want a softer or more affirming reflection style, edit the "Tone" section in the skill. If you want it harsher, do the opposite. The default is calibrated for someone who wants a real signal, not a hype machine.

## License

MIT — do whatever you want with it. Attribution appreciated but not required.

## Author

Built by [Katie Megginson](https://github.com/katieamegginson).
