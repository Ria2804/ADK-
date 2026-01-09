# ADK-
Overview

This project implements a minimal conversational AI referee for a Rock–Paper–Scissors–Plus game.
The bot enforces game rules, validates moves, tracks state across turns, and determines outcomes for a best-of-3 match between the user and the bot.

The solution is designed to demonstrate logical reasoning, state modeling, and clean agent-tool separation using Google ADK.

Think of it as a calm referee with a whistle, not a chaotic gamer shouting “BRO YOU CHEATED”.

Game Rules (Explained by the Bot)

Best of 3 rounds

Valid moves: rock, paper, scissors, bomb

bomb beats all other moves

bomb can be used only once per player

bomb vs bomb results in a draw

Invalid input wastes the round

Game ends automatically after 3 rounds

Short, sweet, no rulebook trauma.

State Model

The game state is maintained as a persistent Python dictionary, ensuring continuity across turns without relying on prompts alone.

State Fields

round: Current round number

user: User score

bot: Bot score

user_bomb: Tracks if the user has used the bomb

bot_bomb: Tracks if the bot has used the bomb

This approach ensures:

No hidden logic in prompts

Clear and auditable state transitions

Compliance with ADK tooling expectations

Corporate translation: single source of truth.

Agent and Tool Design
Agent

A single ADK agent acts as the referee.
Its responsibility is limited to:

Explaining rules

Asking for user input

Calling tools

Presenting results

The agent does not store or mutate game state directly.

Because separation of concerns is not just a buzzword, it is survival.

Tools
1. validate_move

Purpose:

Normalizes user input

Checks move validity

Prevents bomb reuse

Returns:

"INVALID" for invalid input

"BOMB_USED" if bomb is reused

Valid move otherwise

This tool acts as the gatekeeper. No valid move, no glory.

2. play_round

Purpose:

Executes a single round

Randomly selects bot move

Enforces bomb constraints

Updates game state

Calculates round outcome

Responsibilities include:

Score updates

Round increments

Final result formatting

State mutation happens only here, keeping logic centralized and predictable.

Game Flow

Agent explains rules in under 5 lines

User inputs a move

validate_move checks correctness

play_round resolves outcome

State updates persist across turns

Game ends automatically after 3 rounds

No infinite loops. No awkward silence. No crashes.

Technical Constraints Compliance

Language: Python

Framework: Google ADK

Tools explicitly defined and used

No databases

No external APIs

No UI frameworks

No long-running servers

Minimal. Focused. Intentionally boring infrastructure.

Tradeoffs Made

Game state is stored globally for simplicity instead of encapsulating it in a class

Bot move selection is random rather than strategic

CLI-style conversational loop instead of a richer interface

These choices prioritize clarity and correctness over overengineering.

Because sometimes less code is more IQ.

Future Improvements

If given more time, I would:

Encapsulate state in a dedicated GameState class

Add structured JSON outputs for easier UI integration

Introduce bot strategy instead of pure randomness

Improve invalid input feedback with suggestions

Roadmap ready. Budget pending.

How to Run

Ensure Google ADK is installed

Run the Python file

Follow the conversational prompts

Try not to waste your bomb on round one

Final Notes

This project focuses on clean reasoning, explicit state handling, and disciplined agent design, rather than UX polish.
The goal is correctness first, elegance second, vibes always.
