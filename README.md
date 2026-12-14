# Random Formation Engine (RFE)

**A turn-based RPG formation experiment using Excel VBA.**

## Overview

Random Formation Engine (RFE) is an experimental engine that explores dynamic player formation changes in turn-based RPG battles.

In many traditional RPG battle systems, characters return to their original positions or predetermined positions after attacking.

RFE takes a slightly different approach.

When a player leaves the formation to attack, an empty position is created. The remaining players may shift forward, and the attacking player returns to a randomly selected empty position.

As a result, the party formation can change after every attack, even when the attack order remains the same.

## Screenshot

![Random Formation Engine](images/RFE_Screenshot.png)

*Illustrative image of the RFE battle interface.*

## Main Features

- Three player characters and one monster
- Four-slot vertical formation
- Random Shift
- Random Return
- Animated character movement
- Manual Mode
- Animation Mode
- STOP control
- Battle event history logging

## How It Works

1. A player leaves the formation to attack.
2. The remaining players may shift forward.
3. The shift count is randomly determined, including zero.
4. The attacking player waits before returning.
5. An empty formation position is randomly selected.
6. The attacking player returns to that position.
7. The next player takes their turn.

The resulting formation depends on the random decisions made during the battle.

## Development Environment

- Microsoft Excel 2007
- VBA 6.5
- 32-bit Windows environment
- Windows API

## Project Structure

```text
Random-Formation-Engine/
│
├─ README.md
│
├─ src/
│   └─ Random-Formation-Engine.xlsm
│
└─ images/
    └─ RFE_Screenshot.png
```

## Project Status

The Excel file is provided as an experimental prototype.

This project focuses on testing formation movement and random return behavior in a turn-based battle system.

It is not a complete RPG game.

Future development may explore additional formation rules and movement patterns.

## License

The license for this project has not been decided yet.
