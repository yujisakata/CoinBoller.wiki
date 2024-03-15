Coinboller in COBOL: A Minesweeper-like Game
This document explains the code for a game called "Coinboller" written in COBOL. The game appears to be a variant of minesweeper.

# Gameplay Mechanics

Coinboller is a grid-based game where the player attempts to uncover cells without hitting any mines.
The player selects a difficulty level (Beginner, Intermediate, Veteran) that determines the number of mines hidden on the board.
Players use X,Y coordinates and a command (mark as mine, suspect, unknown) to interact with the board.
The game tracks the number of unrevealed cells (N-OPEN) and checks for win/lose conditions.
Winning involves uncovering all non-mine cells, while losing occurs by hitting a mine.

# Data Structures
## The code utilizes various data structures to represent the game's state:

* MAP-CONF: Stores configuration for the difficulty level (likely the number of mines).
* GAME-MAP: A two-dimensional array representing the game board. Cells contain information like "unknown", "mine", or the number of nearby mines.
* POS-INDEX-LIST: A list of characters representing the coordinates (a-z for rows, 1-9 for columns) displayed on the board.
* CURRENT-TIME: Stores the current time used for generating random numbers (seeding).
* CHK-STACK: A stack data structure used to track cells during mine reveal (when a safe cell is opened).

# Functions
## The code includes various functions (paragraphs) that perform specific tasks:

* INIT: Initializes the game by setting up the board, placing mines, and displaying the welcome message.
* DISP: Displays the current game board to the player.
* GET-INPUT: Gets user input for X, Y coordinates and command.
* PARSE-CMD: Parses the user input to extract X, Y, and command.
* EXECUTE-CMD: Executes the user's command (mark, suspect, unknown, open) on the specified cell.
* CHK-START: Initiates the process of revealing cells surrounding an opened safe cell.
* CHK-MINE: Recursively checks neighboring cells, revealing safe ones or calculating nearby mines.
* CMN: Contains helper functions for screen output and parsing.
* DEBUG (Optional): Contains functions for displaying the board with revealed mines (for debugging purposes).

In summary, the provided COBOL code implements the logic for a basic minesweeper game with difficulty levels.