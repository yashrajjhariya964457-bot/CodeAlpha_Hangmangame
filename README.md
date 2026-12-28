# 🎮 Hangman Game

A text-based Hangman game written in Python. Guess the hidden word one letter at a time before you run out of attempts. Built as **Task 1** of the CodeAlpha internship.

## Features

- Picks a random word from a built-in list
- Allows 6 wrong guesses per round
- Shows the word's progress, guesses left and letters already guessed
- Accepts upper or lower case input
- Rejects non-letters, multiple characters and repeated guesses without penalty
- Lets you play multiple rounds

## Requirements

- Python 3.6 or later
- No external libraries (uses the built-in `random` module)

## Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```

2. Run the game:

   ```bash
   python hangman.py
   ```

## How to Play

1. Enter one letter per turn.
2. Each correct letter is revealed in the word.
3. Each wrong letter costs one attempt.
4. Reveal the whole word to win.

## Example

```text
=== HANGMAN ===
Guess the word one letter at a time. You get 6 wrong guesses.

Word: _ _ _ _ _ _
Wrong guesses left: 6
Letters guessed: none
Guess a letter: p
Good guess

Word: p _ _ _ _ _
Wrong guesses left: 6
Letters guessed: p
Guess a letter:
```

## Concepts Used

Functions, loops, conditionals, lists, sets, string methods and the `random` module.

## Possible Improvements

- Add more words and categories
- Draw the hangman using ASCII art
- Add hints and difficulty levels
- Keep score across rounds
