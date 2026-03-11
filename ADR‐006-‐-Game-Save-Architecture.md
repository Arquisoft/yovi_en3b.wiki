# ADR 003: Separation of Matches and Game Saves

## Status
Accepted

## Context
We initially considered tracking game history and board positions directly within the `matches` table. However, updating the database on every turn would overload the server and create a bottleneck.

## Decision
We will create a dedicated `game_saves` table. The `matches` table will only be queried at the start and end of a game. The active game state will only be stored in `game_saves` when the user explicitly clicks the "Save" button or exits the match.

## Consequences
* Massively reduces database load and network traffic. Keeps the `matches` table clean.
* Slightly more complex logic in the backend to manage two tables instead of one.