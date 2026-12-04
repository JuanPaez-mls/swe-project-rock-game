# CLI App

**The project brief is in [PROJECT.md](./PROJECT.md).** Start there.

# Rock, Paper, Scissors

A command-line Rock, Paper, Scissors game written in Python. You play against the computer, round after round, and the game keeps track of your score until you decide to quit.

## What It Does

- Greets you and shows a menu with three options: play a round, view your stats, or exit.
- Lets you type `rock`, `paper`, or `scissors` (capital letters and extra spaces are fine).
- Has the computer pick its move at random, then compares the two moves using the standard rules:
  - Rock beats scissors
  - Scissors beats paper
  - Paper beats rock
- Shows both moves and who won after every round.
- Tracks games won, lost, and tied, plus total games and your win rate as a rounded percentage.
- Shows your final statistics when you exit.
- Never crashes on bad input. If you type something invalid, you get a warning and a chance to try again.

## Requirements

- Python 3.6 or newer
- `pytest` (only needed if you want to run the tests)

The game itself uses only Python's standard library, so there is nothing to install just to play.

## How to Run

1. Open a terminal in the project folder.
2. Start the game:

   ```
   python main.py
   ```

   On Mac or Linux, use `python3 main.py` if `python` doesn't work.

To run the tests (optional):

```
pip install -r requirements.txt
pytest