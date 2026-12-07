Hangman Word Guessing Game (Console)
Project Description
Hangman is an interactive, terminal-based word guessing game developed using Python. The program selects a secret word, and the player tries to guess it one letter at a time within six incorrect attempts.
Features
- Randomly selects a word from a built-in word list.
- Displays the hidden word using underscores.
- Shows ASCII hangman artwork as incorrect guesses increase.
- Tracks previously guessed letters.
- Prevents duplicate guesses from reducing the remaining attempts.
- Validates input to accept one alphabetic letter at a time.
- Supports replaying the game.
Technologies Used
- Python 3
- random module
- Sets and strings
- Loops and conditional statements
Project Structure
Project-1-Hangman/
└── hangman.py
How to Run
1. Install Python 3.
2. Download or clone this repository.
3. Open a terminal in the project folder.
4. Run:
   python hangman.py
5. Enter one letter when prompted.
6. Type y to play another round or n to exit.
Game Rules
- Guess the secret word one letter at a time.
Stock Portfolio Performance Tracker
Project Description
The Stock Portfolio Performance Tracker is a command-line Python application that calculates the value and performance of stock holdings. Users enter a stock ticker, share quantity, purchase price, and current price. The program calculates invested value, market value, and gain or loss for each holding and the overall portfolio.
Features
- Accepts multiple stock positions.
- Validates numeric inputs.
- Calculates invested value for each holding.
- Calculates current market value using the current price entered by the user.
- Calculates gain or loss and percentage return.
- Displays an overall portfolio summary.
- Saves transaction records to a CSV file.
- Rule-Based Interactive Terminal Assistant / Chatbot
Project Description
This project is a rule-based customer support chatbot built with Python. It reads user input, recognizes greetings and keywords, searches a JSON FAQ dataset, and returns a matching response. It also provides a fallback message when it cannot find an answer and supports commands to end the conversation.
Features
- Recognizes greetings such as hello, hi, and hey.
- Answers business-hours questions.
- Answers internship project submission questions.
- Answers certificate-related questions.
- Uses regular expressions to normalize and extract words from user input.
- Matches questions against FAQ keywords.
- Provides a fallback response for unrecognized queries.
- Supports bye, exit, and quit commands.
- Keeps FAQ questions and answers in a separate JSON file.
Technologies Used
- Python 3
- re module (regular expressions)
- json module
- pathlib module
Project Structure
Project-4-Rule-Based-Chatbot/
├── chatbot.py
└── sample_faq.json
How to Run
1. Install Python 3.
2. Keep chatbot.py and sample_faq.json in the same folder.
3. Open a terminal in the project folder.
4. Run:
   python chatbot.py
5. Type a greeting or one of the supported FAQ questions.
6. Type bye, exit, or quit to close the chatbot.
Sample Questions
- Hello
- What are your hours of operation?
- How do I submit my internship project?
- When will I receive my certificate?
- Tell me about Python (demonstrates the fallback response)
Sample FAQ Responses
- Business hours: Monday through Friday, 9:00 AM to 6:00 PM IST.
- Internship project submission: Submit the public GitHub repository link through the Student Workspace.
- Certificate: Certificates are reviewed and issued within 3–5 business days after the code review.
These answers are the sample data included in sample_faq.json. Update that file to customize the chatbot for another organization or topic.
How It Works
1. The program loads FAQ information from sample_faq.json.
2. It normalizes the user's input by converting it to lowercase and trimming extra whitespace.
3. It checks for greeting and exit commands.
4. It compares words in the user's message with keywords from each FAQ question.
5. It returns the best matching answer or a fallback message.
- Each incorrect new letter uses one attempt.
- Repeating a guessed letter does not use an attempt.
- Guess the full word before six incorrect guesses to win.
