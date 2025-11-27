# How to Play the Game

The Jeopardy-style game begins by running the **Main.java** file. Once launched, the game automatically loads all categories and questions from the provided JSON file, builds the game board, and prepares the players for the first turn.

Players take turns interacting with the board through simple text-based input. The general flow of each turn is as follows:

* The current player is shown the full Jeopardy board, including all categories and the available question values. Values that have already been attempted appear marked with X and cannot be selected again.

* The player is prompted to choose a category. The category name must be typed exactly as shown on the board. If the category has no remaining questions, the player will be asked to select a different one.

* After selecting a valid category, the player is asked to choose a question value from the available options. Only values that are not yet used may be selected.

* The game then displays the question text along with four multiple-choice options labeled A, B, C, and D. The player answers by entering one of these letters.

* If the chosen answer is correct, the player earns the point value of the question. If the answer is incorrect, the same value is deducted from the player’s score.

* Once a question is answered, it is permanently marked as used and cannot be selected again in the game.

* Play continues with the next player, and turns alternate until all questions across all categories have been used or the instructor-defined ending condition is reached.


***

