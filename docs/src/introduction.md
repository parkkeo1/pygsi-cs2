# Introduction

pygsi is a Python library to interface with CS2's Game State Integration.

[Game State Integration][gsi] (GSI) is a feature built into Counter-Strike 2. CS2 reads a config file that holds a URL, and while a game is running, it sends HTTP POST requests to that URL. Each request carries JSON that describes the current map, round, and player.

pygsi runs the server that receives those requests. It parses each payload into typed [Pydantic] models and keeps the latest state for each player it tracks.

A payload only describes the game as it is right now, though. It doesn't say what changed. To find out, pygsi compares each payload with the one before it. When the comparison shows that something happened, such as a round starting, the bomb going down, or a kill, pygsi calls the async handlers registered for that event.

## Players, Not Observers

pygsi is for players in a match, not for spectators or observers.

An observer's client sends much more than a player's does, such as every player's position and who's carrying the bomb. A player's own client sends none of that, so pygsi only models what a player's client sends. [Limitations](./reference/limitations.md) lists what's missing, and the draft [CS2 GSI spec](./reference/cs2-gsi-spec.md) covers every field CS2 can send.

## Who This Book Is For

This book is for Python developers who want to write code that reacts to CS2 games. It assumes some comfort with `async def` and `await`, but no knowledge of GSI.

The first two chapters, [Installation and CS2 Setup](./installation.md) and the [Quick Start](./quick-start.md), get a script running. The rest of the book can be read in any order.

[gsi]: https://developer.valvesoftware.com/wiki/Counter-Strike:_Global_Offensive_Game_State_Integration
[Pydantic]: https://docs.pydantic.dev/
