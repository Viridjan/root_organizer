# Index

## Files

| Path | What it is |
|---|---|
| `INDEX.md` | This file: repo map and where to make common changes. |
| `single.sc` | SolidCraft design: single box. |
| `single_thin.sc` | SolidCraft design: thin single box. |
| `double.sc` | SolidCraft design: double box. |
| `wide.sc` | SolidCraft design: wide box. |
| `split.sc` | SolidCraft design: split box. |
| `split_thin.sc` | SolidCraft design: thin split box. |
| `deck.sc` | SolidCraft design: card deck box. |
| `nocard.sc` | SolidCraft design: box without cards. |
| `prints/` | One 3MF per printed box. |
| `root_organizer_A1.3mf` | Bambu Studio project with all the plates. |
| `.bambu/` | `plates.py` builds the Bambu project; reference settings. |
| `makerworld/` | OpenSCAD customizer versions, listings, images, print profiles. |
| `markers/` | Frog clearing marker and its build scripts. |
| `TODO.md` | Open tasks. |
| `LICENSE` | License. |
| `.gitignore` | Files git ignores. |
| `README.md` | What the organizer is and what it is used with. |
| `CLAUDE.md` | How the designs are built, and rules for Claude Code sessions. |

## To change X, edit Y

| To change | Edit |
|---|---|
| A box shape | Its `.sc` file, then the 3MF in `prints/` and the matching `makerworld/src/` file |
| The print project | `.bambu/plates.py` |
| A MakerWorld version | `makerworld/src/`, then `makerworld/build.py`; never the generated `makerworld/*.scad` |
| MakerWorld texts | `makerworld/LISTINGS.md` |
| The frog marker | `markers/frog_marker.sc`, `markers/build.py` |
