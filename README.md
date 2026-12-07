# Multiplayer Number Guessing Game in C

A console-based multiplayer number guessing game built using C. I developed this project to practice core programming concepts and improve my problem-solving skills by building an interactive game.

## Features

- Supports 2 to 10 players.
- Generates a random number between 1 and 100 for each player.
- Provides feedback when a guess is too high or too low.
- Counts and stores each player's valid attempts using an array.
- Displays a final scoreboard and declares the winner based on the fewest attempts.
- Handles tied scores and invalid input.

## Technologies Used

- C Programming Language
- GCC / MinGW Compiler
- Visual Studio Code

## Concepts Used

- Functions
- Arrays
- Loops and conditional statements
- Random number generation using `rand()` and `srand()`
- Input validation

## How to Run

1. Download or clone this repository.
2. Open the project folder in VS Code or a terminal.
3. Compile the source code:

   ```bash
   gcc main.c -o game
   ```

4. Run the program on Windows PowerShell:

   ```powershell
   .\game.exe
   ```

   On Linux or macOS:

   ```bash
   ./game
   ```

## How to Play

Enter the number of players. Each player takes a turn guessing a random number. Use the hints to find the correct number in as few attempts as possible. At the end, the program displays the scores and announces the winner or a tie.

## Project Structure

```text
Multiplayer-Number-Guessing-Game/
├── main.c
└── README.md
```

## Project Demo

[LinkedIn project post](https://lnkd.in/p/dxTPtfc7)

## Author

Mohd Kaif

**Source note:** This version is a reconstruction of my earlier multiplayer project based on the features described in the LinkedIn post.
