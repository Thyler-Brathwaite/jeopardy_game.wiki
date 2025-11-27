# AppTest
<img width="966" height="277" alt="image" src="https://github.com/user-attachments/assets/1b07215f-09f8-4159-a542-1a5516125b35" />

***
The AppTest class provides a basic check to ensure that the project’s testing is correctly configured and that the JUnit is running as expected. This test is automatically included when using the Maven quickstart template. The method shouldAnswerWithTrue() contains a single assertion assertTrue(true)which always passes. This test is important because it confirms that the Maven project, JUnit 5 dependencies and the test execution pipeline are correctly set up. It ensures that there are no build errors, missing dependencies or configuration issues that would prevent the test suite from executing. The test does not validate any game logic, it establishes a working glow for t functional tests such as QuestionTest, CategoryTest, BoardTest, and TurnManagerTest.

# BoardTest
<img width="960" height="677" alt="image" src="https://github.com/user-attachments/assets/4d145848-976d-44ed-bb9d-024b702b73ca" />

***
The BoardTest class focuses on validating the behaviour of the Board class, which is responsible for holding all categories and representing the  Jeopardy board state. Since the board is the main structure that players interact with when selecting categories and question values, it is  crucial that it correctly reflects the status of its questions. The primary test in this class checks the allQuestionsAnswered() method. In this test, one or more categories are created and populated with Question objects that are then added to the board. Initially, none of the questions are marked as used so the method is expected to return false, indicating that there are still available questions on the board. After, all questions are explicitly marked as used, and the method is called again to verify that it now returns true, signaling that the game can end because there are no remaining unanswered questions.

# CategoryTest
<img width="969" height="653" alt="image" src="https://github.com/user-attachments/assets/238a72bd-47d5-446c-849e-0157cca7b306" />

 ***
The CategoryTest class validates the behaviour of the Category class, which is responsible for grouping related questions under a single category. Because the Jeopardy board depends on each category functioning consistently this test ensures the reliability of category operations. The test begins by confirming that adding a question to a category using addQuestion() correctly stores questions in the internal list. It then verifies that findQuestion(price) successfully retrieves the correct question when the price exists within the category, ensuring that question lookup during gameplay is accurate. An additional test confirms when a price does not correspond to any question in the category, the method returns null allowing the game loop to handle invalid selections without crashing.
# EventLogTest
<img width="966" height="560" alt="image" src="https://github.com/user-attachments/assets/d362788a-04e8-4649-a5d9-08f05d621de7" />

***
The EventLogTest class confirms the correctness of the logging functionality implemented in the EventLog class, which is responsible for recording a  turn by turn history of the game in CSV format. Since this log can be used for auditing, debugging, or analysis, it is important that each entry is accurate and properly formatted. The first test in this class constructs a sample TurnSummary with realistic data, including player name, category, question value, question text, answer given, correctness, points earned, and running total. It then calls LogEvent() with a test CSV file path and checks that the file is created and contains exactly one line after logging. The line is split on commas to ensure that the expected number of fields is present and that each field matches the corresponding values from the TurnSummary (excluding the timestamp, which is dynamic). Another test checks data sanitization by using a TurnSummary where the question text and answer contain commas; after logging, the test confirms that these commas have been replaced by semicolons in the CSV line so that the structure of the file is not broken.
# JsonQuestionLoaderTest
<img width="973" height="474" alt="image" src="https://github.com/user-attachments/assets/170385b2-50c3-40ad-8ba1-b1d6d7400563" />

***
lll
# QuestionTest
<img width="942" height="712" alt="image" src="https://github.com/user-attachments/assets/bab796b2-d754-4a1f-a2ec-154daab07fb1" />

***
The QuestionTest class confirms the reliability and correctness of the core behaviours implemented in the Question class. Since every turn in the game depends on accurate question handling, this test  ensures that a Question object behaves predictably under various conditions. The first test validates the “used” flag by confirming that the newly created questions are initially unused and that the invoking markUsed() correctly changes their state. The second test checks the price-handling functionality by verifying the value assigned through setPrice() is properly stored and retrieved by getPrice(). The remaining tests focuses on answer evaluation, one test confirms that providing the correct answer returns a response indicating correctness, while another ensures that incorrect answers produce an appropriate feedback message containing the correct answer.
# TurnManagerTest
<img width="982" height="287" alt="image" src="https://github.com/user-attachments/assets/99585568-8182-44c8-8ac9-bbb5fc85e885" />

***
The TurnManagerTest class is designed as an end to end test that validates the full flow of a single player’s turn making it one of the most important tests in the suite. This test exercises multiple components working together, including JsonQuestionLoader, Board, Player, TurnManager, the Command classes, and the inputh andling logic. The test begins by loading the real JSON question file using JsonQuestionLoader and populating a Board with categories and questions as they would appear in the actual game. It then creates a Player object and a TurnManager instance. To simulate real user interaction without manual typing, the test redirects System.in to a ByteArrayInputStream containing a  sequence of inputs,  a valid category name (“Variables & Data Types”)  a valid question value (“100”), and a correct answer option (“A”). When PlayTurn() is invoked the system goes through the full process of displaying the board, prompting for category and question selection, showing the question, accepting the answer, updating the score, and constructing a TurnSummary. The test concludes by asserting that the summary contains the expected player name, category, question value, question text, answer given, correctness flag, points earned, running total, and turn number.