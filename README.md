# Hangman

A simple word-guessing game written in Python. Try to guess the hidden word one letter at a time before you run out of lives!

## How to Play

- The game randomly selects a word.
- Guess one letter per turn.
- Correct guesses reveal the letter in the word.
- Incorrect guesses use up a life and add to the Hangman drawing.
- Guess the word before you run out of lives to win.

## Requirements

- Python 3
- No external packages required 

## Run the Game

If the game is in a Jupyter notebook, run the cells in order, then call:

```python
play_game()
```

## Features
- Random word selection
- Input validation
- Tracking of guessed and incorrect letters
- A Hangman drawing that changes after incorrect guesses
- Win and lose messages

## Possible Improvements
- Add more words or choose a difficulty level
- Let the player start another round
- Keep score across multiple games
