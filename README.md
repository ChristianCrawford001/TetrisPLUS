# TetrisPLUS

A Tetris-style falling block game written in Java, with two extra shapes that aren't in the original:
the **U** and the **Plus**. They're harder to fit together, so you have to plan further ahead.

![TetrisPLUS gameplay, with pink U pieces and purple Plus pieces on the board](images/gameplay.png)

## Features

- Nine shapes: the seven classic ones, plus the U and the Plus
- Hold a piece and swap it back in later
- A ghost piece that shows where your block will land
- A preview of the next piece
- 100 points for every line you clear
- Restart straight from the game over screen

## Controls

| Key | Action |
| --- | --- |
| ← → | Move |
| ↑ | Rotate |
| ↓ | Soft drop |
| Space | Hard drop |
| C / Shift | Hold |
| Enter | Restart after game over |

## Run it

You need Java 11 or newer. From the project folder:

```bash
java src/Tetris.java
```

## How it's built

The whole game is in `src/Tetris.java` and uses Java Swing, with no other libraries.

- `Tetris` opens the window.
- `GamePanel` runs the game: movement, collisions, clearing lines, scoring and drawing.
- `Piece` holds the shapes and their colors.

I made this to practice programming and problem solving, especially moving and rotating pieces
correctly and detecting full lines.
