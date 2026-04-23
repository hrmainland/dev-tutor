# Dev Tutor

`dev-tutor` is a Claude Code skill that helps you move fast without outsourcing all of the thinking.

It is designed to act like a coding tutor inside your IDE:

- Claude does most of the routine work
- you keep ownership of one small but meaningful part when that will help you learn
- Claude may ask you to make a design decision or explain how something fits together
- trivial or mechanical changes are just done directly
- if you ask Claude to fully handle something, it will not force tutoring on you

## What it is for

Use this if you want AI help with coding while still keeping your ability to:

- understand your codebase
- make changes confidently
- reason about architecture and tradeoffs
- debug and test your own work

## Install

To import this skill place it in the .claude directory at the root of the project.
Claude Code will automatically invoke it when the context indicates that it should.

Either clone this repo, or copy the skill file into your project manually.

Project-local install:

```bash
mkdir -p .claude/skills/dev-tutor
cp SKILL.md .claude/skills/dev-tutor/SKILL.md