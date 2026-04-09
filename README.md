# MVP Refiner - Claude Code Skill

A Claude Code skill that helps refine fuzzy ideas into minimum viable products (MVPs) through structured multi-round questioning.

## What it does

When you have a vague product idea, this skill guides you through three thinking steps:

1. **Socratic Questioning** - Clarifies the problem, target users, and pain points through focused questions
2. **First Principles Thinking** - Strips away industry conventions to find the fundamental problem
3. **Occam's Razor** - Simplifies to the minimum executable validation plan

At the end, you get a structured **MVP Definition Card** with: problem statement, target user, core value proposition, minimum feature set, and validation method.

## Language

This skill conducts conversations in **Chinese (Mandarin)**. All prompts, questions, and outputs are in Chinese.

## Installation

### Option 1: Install the .skill file

Download `mvp-refiner.skill` and run:

```bash
claude install-skill mvp-refiner.skill
```

### Option 2: Manual installation

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/mvp-refiner
cp SKILL.md ~/.claude/skills/mvp-refiner/SKILL.md
```

## Usage

Simply describe your product idea to Claude Code. The skill triggers automatically when you mention:

- Having a product idea you want to flesh out
- Wanting to define an MVP
- Needing to validate whether an idea is feasible
- Discussing feature prioritization or product planning

Or invoke it directly:

```
/mvp-refiner I want to build a tool that helps freelancers manage their clients
```

## Example

**You:** I want to build a voice-based family calendar that syncs between couples.

**MVP Refiner:** Asks clarifying questions about who has this problem, how they currently solve it, what specifically is painful about existing solutions...

After 3 rounds of dialogue, outputs a structured MVP card with the minimum feature set and a concrete validation plan.

## How it works

The skill acts as a product mentor, not an answer machine. It:

- Asks 2-3 questions at a time (not overwhelming)
- Waits for your response before proceeding to the next step
- Challenges assumptions with warmth
- Refuses to jump to solutions before understanding the problem
- Outputs a concrete, actionable MVP definition at the end

## License

MIT
