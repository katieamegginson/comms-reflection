# Connectors

## How tool references work

This plugin uses `~~category` as a placeholder for whatever tool the user has connected in that category. It's written to be tool-agnostic — it describes the workflow in terms of categories rather than naming specific products.

## Connectors for this plugin

| Category | Placeholder | Options |
|----------|-------------|---------|
| Meeting notes | `~~meeting notes` | Granola, Otter, Fireflies, Read.ai, manual notes |
| Chat | `~~chat` | Slack, Microsoft Teams, Discord |

## Setup

You'll need one of each to get the most out of this plugin:

- A **meeting notes** tool that produces transcripts or detailed notes of your meetings.
- A **chat** tool where most of your written work communication happens.

You'll also want a local folder where the daily reflections get saved. The skill will ask you to point to one the first time it runs, or you can pre-mount one called `Daily Coaching` (or any name you like).
