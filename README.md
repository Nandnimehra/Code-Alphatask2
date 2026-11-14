# 🎮 Hangman Game

A console-based Hangman game in Python where the player guesses a randomly chosen word one letter at a time, with a limit of 6 incorrect guesses.

## Features
- Random word selected from 5 predefined words
- Maximum of 6 incorrect guesses
- Input validation (single letters only, no repeated guesses)
- Shows guessed letters and remaining attempts
- Win and lose messages that reveal the word

## Concepts Used
- `random` module
- Lists, sets, and strings
- `while` and `for` loops
- Conditional logic and input validation

## Word List
`PYTHON`, `CODE`, `PROGRAM`, `HANGMAN`, `ALGORITHM`

## How to Run
```bash
python hangman.py
```
Uncomment `hangman_game()` at the bottom of the file first.

## How to Play
1. A random word is chosen and shown as underscores.
2. Guess one letter at a time.
3. Correct guesses reveal the letter in the word.
4. 6 wrong guesses and the game is over.

## Future Improvements
- ASCII hangman drawing
- Difficulty levels and a bigger word list
- Replay option and score tracking

## Author
[Your Name] | CodeAlpha Python Programming Internship
