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
# File Format
he game loads all categories, questions, and multiple-choice options from the provided JSON file named sample_game_JSON.json. This file is stored in the project’s resources/ directory and follows a structured format where each category contains an array of questions, each with a price, text, correct answer, and option set.

When the game starts, the user is prompted to select the file format to load. Typing json and pressing Enter instructs the system to automatically load the default JSON file from the resources/sample_game_JSON.json path and populate the game board accordingly. This ensures a consistent and repeatable initialization process each time the game is started.

This file is placed in the project root/resources folder.
[JSON File](https://github.com/user-attachments/files/23796432/sample_game_JSON.json)
# AI-Usage

Use of AI was mainly used for File Reading and Generating the report
## AI Prompts

* How to read a JSON File in Java
* How to read a CSV File in Java
* How to read a XML File in Java
* Give an in depth explanation on the Observer Pattern
* Explain Command Pattern and Invoking
* Explain Liskov in SOLID Principle in detail

## AI Generated Code

<img width="307" height="61" alt="image" src="https://github.com/user-attachments/assets/545085e7-4e47-48ef-aa6c-fb1f2f75c3cd" /> <img width="702" height="514" alt="image" src="https://github.com/user-attachments/assets/9307e3f9-5af7-45db-9c60-406919d7ed52" />

<img width="527" height="396" alt="image" src="https://github.com/user-attachments/assets/fd0dcf63-bcf1-49f1-81e9-197b71f1937b" />

<img width="672" height="276" alt="image" src="https://github.com/user-attachments/assets/a7dc634b-85df-40d9-97db-5edd17239e85" />

