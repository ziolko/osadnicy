# Kasztelania (Osada 3D)

> **This game needs [YOLO!](#requirements) to run.** It is a YOLO! tool written in the
> YOLO! language: it has no executable of its own and does not run in a browser, in a
> terminal or on its own. Open it from YOLO!'s list of tools.

![Kasztelania: a settlement on an island, with roads, carriers, workshops and the castle](screenshot.png)

A 3D settlement-building game. Your settlers land on an unknown island. You fell trees,
saw planks, quarry stone, lay roads between flags and push your borders out with guard
posts, until your forges give swords, your brewery gives beer and you can take the
robbers' strongholds that hold the rest of the island.

The game's text is in Polish.

## Requirements

- **YOLO!**, the app of small tools you run yourself. The game uses YOLO!'s panel,
  its 3D stage, its keyboard and frame clock, and its storage folder. Without YOLO!
  none of it exists, so the code cannot run anywhere else.
- A computer with 3D graphics. When YOLO! reports that there is none, the game shows
  the reason instead of the island.

## Running it

1. Put this folder where YOLO! keeps its tools (here that is `~/Tools`, where every tool
   is a folder with its own `tool.json`).
2. Open **Osada 3D** from YOLO!'s list of tools.

YOLO! compiles the YOLO! sources when the tool starts; there is no build step. To check
the code without running it:

```
/Applications/YOLO!.app/Contents/MacOS/jit check main.yolo
```

## What there is to do

- **Economy:** woodcutters, foresters, quarries, fishers, wells, sawmills, farms, mills,
  bakeries, breweries, mines, smelters, an armory and a mint. Goods are carried flag
  to flag by carriers, one on each stretch of road.
- **Borders and war:** guard posts, towers and forts push your borders out; soldiers
  armed with a sword, a shield and a beer attack the robbers' strongholds, and the
  robbers raid back.
- **Fame and ranks:** everything you make earns fame. The settlement rises from Osada
  to Kasztelania, and each rank gives a reward and a lasting perk.
- **Merchants' contracts:** make so many of a good in five minutes, for fame and a reward.
- **Events:** a merchant ship, wanderers, a bard, a robber messenger demanding tribute,
  mercenaries, rats in the granary and more, each with a choice to make.
- **Treasures:** chests under columns of golden light; push your border over one to
  claim it.
- **Difficulty and records:** mild, usual or harsh robbers, and the fastest victory for each.
- **Duel over the network:** two players, each with a castle and an economy, no robbers.
  YOLO! opens the port (7777) to this computer only, so a player on another computer
  connects through a tunnel, for example `ssh -L 7777:127.0.0.1:7777 host-computer`, and
  joins `127.0.0.1`. Both players need the same version of the game.

## Controls

| Keys | What they do |
| --- | --- |
| W A S D, arrows, or drag the map | move the camera |
| Q E | turn the camera |
| R F | zoom in and out |
| Space | building help: what fits where, and the ores under the mountains |
| 1 2 3, P | game speed and pause (not in a duel) |
| Esc, right mouse button | cancel the choice |

Click free land to build, a flag to lay a road from it, and a building to see what it
does.

## Saving

The game saves itself in its YOLO! storage folder, every 40 seconds and whenever YOLO!
closes or restarts it, and goes on exactly where it was left. A game alone is kept
while a duel is played.

## The code

| File | What is in it |
| --- | --- |
| `main.yolo` | the tool: the panel, input, the frame loop, saving and the duel's networking |
| `sim.yolo` | the whole simulation: roads, carriers, goods, buildings, war, fame, events |
| `data.yolo` | goods, buildings and what each does; ranks and their perks |
| `grid.yolo` | the island: the triangular lattice, terrain, ores |
| `draw.yolo` | what is put on the 3D stage each frame |
| `models.yolo`, `shape.yolo` | the buildings, people and goods, made from code |
| `hud.yolo` | everything over the picture: panels, buttons, cards |
| `link.yolo` | the duel's line protocol |
| `save.yolo` | an older text form of a saved settlement |

All models are made in code; there are no image or model files.
