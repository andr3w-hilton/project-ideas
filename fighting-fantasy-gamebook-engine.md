# Fighting Fantasy-Style Gamebook Engine

A digital gamebook engine inspired by Ian Livingstone's Fighting Fantasy series. Branching narrative adventures with dice combat, inventory puzzles, and that classic "which door do you open?" tension.

## Core Mechanics
- Branching narrative with numbered passages
- Classic FF stat trio: Skill, Stamina, Luck
- Dice-based combat with "Test your Luck" risk/reward
- Inventory system — collect items, use them at key moments to unlock hidden paths
- Multiple endings based on choices and items collected

## Tech
- Python backend (FastAPI or async WebSocket)
- Vanilla JS frontend — no build tools needed
- Adventures defined in JSON/YAML (data-driven engine)
- Atmospheric retro UI: parchment textures, pixel art portraits

## Stretch Goals
- LLM integration to dynamically describe scenes or generate passage text
- Adventure editor for creating new stories
- Multiple adventures sharing the same engine

## Build Plan
- Day 1: Passages rendering with choices
- Day 2: Combat system
- Day 3: Inventory and item-gated paths
- Day 4+: Polish, atmosphere, content

## Inspiration
- Fighting Fantasy (Ian Livingstone & Steve Jackson)
- Choose Your Own Adventure
- Sorcery! (inkle studios)
