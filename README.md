# Kiro Agile skill gallery

Steering and skills for [Kiro](https://kiro.dev) that help a development team use AI consistently in an Agile process: approval gates at each stage, an item record, quality scorecards and round counting, security rules, and Java/Spring and Angular standards.

## Structure

```
files/steering/   9 steering files (always, auto, manual)
files/skills/     12 skills
```

## Install

Copy `files/steering/*` to `.kiro/steering/` and `files/skills/*` to `.kiro/skills/` in your repo, or upload both folders to Files in Kiro Enterprise Management.

## Your organization's details

The steering is written for any team ("the organization", "the identity provider", `PRJ-123`). Put your own details in one extra steering file with `inclusion: always` instead of editing the gallery files, so you can take new gallery versions as they are. For example: your ticket prefix, identity provider and gateway, container platform and secret store, internal artifact repository, business terms to keep as written, and the regulations that apply.

## Calling skills and the process

In Kiro CLI with the v3 agent engine, skills and `auto` steering were not loaded from natural prompts in our tests. Name the skill ("Use skill viet-unit-test: ...") and allow it when Kiro asks. `ai-sdlc-scope` (always) tells Kiro when the Agile process applies and keeps the approval gates in force, so work on a ticket loads `ai-sdlc-agile` without naming it.

## Acknowledgements

Some engineering rules in the skills (test experiments, debugging steps, review labels, task sizing, verification before claiming done) are adapted from [obra/superpowers](https://github.com/obra/superpowers) and [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills), both MIT.

## License

MIT
