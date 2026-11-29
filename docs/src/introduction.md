# Introduction

pygsi is a Python library for reacting to live Counter-Strike 2 matches through [Game State Integration][gsi] (GSI). It runs the server that CS2 sends its game state to, and calls async handlers when something happens in the match, like a kill, a bomb plant, or the end of a round. It keeps typed state for each player, and one server can track several players at once.

pygsi is for players in a match. It doesn't support spectators or observers.

## How GSI Works

CS2 reads a config file that holds a URL. While a game is running, it sends HTTP POST requests to that URL, and each one carries JSON describing the current map, round, and player.

A payload only describes the game as it is right now. It doesn't say what changed. So pygsi compares each payload with the one before it. If the player's kill count went up between the two, for example, the player got a kill.

## Players, Not Observers

An observer's client sends much more than a player's does, such as every player's position and who's carrying the bomb. A player's own client sends none of that, so pygsi only models what a player's client sends. [Limitations](./reference/limitations.md) lists what's missing, and the draft [CS2 GSI spec](./reference/cs2-gsi-spec.md) covers every field CS2 can send.

## Who This Book Is For

This book is for Python developers who want to write code that reacts to CS2 games. It assumes some comfort with `async def` and `await`, but no knowledge of GSI.

The first two chapters, [Installation and CS2 Setup](./installation.md) and the [Quick Start](./quick-start.md), get a script running. The rest of the book can be read in any order.

[gsi]: https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration
