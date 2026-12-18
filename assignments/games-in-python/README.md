# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a Hangman game where players guess letters to reveal a hidden word before running out of attempts. Practice Python string manipulation, loops, conditionals, random selection, and user input.

## 📝 Tasks

### 🛠️ Select a Word and Display Progress

#### Description
Set up the game by randomly choosing a secret word from a predefined list. Show the player an underscore for each letter they have not guessed yet.

#### Requirements
Completed program should:

- Randomly select a word from a predefined list of words.
- Display an underscore for each letter in the secret word at the start of the game.
- Show revealed letters and underscores separated by spaces, such as `p _ t _ _ n` for the word `python` after guessing `p`, `t`, and `n`.

### 🛠️ Process Guesses and End the Game

#### Description
Use a loop to accept letter guesses and update the displayed word. Track the remaining incorrect guesses and tell the player whether they win or lose.

#### Requirements
Completed program should:

- Accept one letter guess at a time using `input()`.
- Reveal every occurrence of a correctly guessed letter in the secret word.
- Start with a fixed number of allowed incorrect guesses and display how many remain after each guess.
- Decrease the remaining incorrect guesses by one when a guessed letter is not in the secret word.
- End the game when the player reveals the entire word or has no incorrect guesses remaining.
- Display a win message when the player guesses the word, or a lose message revealing the secret word when attempts run out.
