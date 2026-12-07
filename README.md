# tasks
# Rule-Based Interactive Terminal Assistant / Chatbot

## Project Description
The Rule-Based Interactive Terminal Assistant is a Python-based chatbot designed to provide simple and quick responses to user queries. It uses keywords and regular expressions to understand user input and provide suitable answers.

The chatbot can answer questions about business hours, product FAQs, and general customer support queries. It also provides fallback responses when it does not understand the user's question.

## Objectives
- To develop an interactive chatbot using Python.
- To recognize multiple user intents.
- To provide responses based on predefined rules.
- To handle unknown questions.
- To create a simple terminal-based conversational experience.

## Technologies Used
- **Programming Language:** Python 3
- **Modules:** re (Regular Expressions)
- **Data Format:** JSON
- **Platform:** VS Code / Python IDLE / Terminal

## Features
1. Keyword-based user input recognition.
2. Regular expression matching.
3. Answers to business-hours questions.
4. Product FAQ support.
5. Contextual responses.
6. Fallback messages for unknown queries.
7. Exit commands such as `bye`, `exit`, and `quit`.

## Project Structure

```text
Rule-Based-Chatbot/
│
├── chatbot.py
├── faq.json
└── README.md
```

## How to Run the Project

**Step 1:** Install Python 3 on your computer.

**Step 2:** Create a project folder named `Rule-Based-Chatbot`.

**Step 3:** Create a Python file named `chatbot.py`.

**Step 4:** Create a JSON file named `faq.json` for storing frequently asked questions and answers.

**Step 5:** Open the project folder in VS Code.

**Step 6:** Open the terminal and execute:

```bash
python chatbot.py
```

## Example Interaction

```text
Welcome to the Rule-Based Chatbot!

You: Hello
Bot: Hello! How can I help you?

You: What are your business hours?
Bot: Our business hours are 9 AM to 6 PM.

You: Tell me about products
Bot: Please tell me which product you want to know about.

You: bye
Bot: Thank you! Have a nice day!
```

*The responses above are illustrative; actual responses depend on the rules and FAQ data in your code.*

## Learning Outcomes
- Understanding Python functions and conditional statements.
- Working with regular expressions.
- Reading and processing JSON data.
- Implementing rule-based intent recognition.
- Developing interactive command-line applications.

## Conclusion
This project demonstrates how Python can be used to develop a simple rule-based conversational assistant. It helps users receive quick answers to common questions and provides a foundation for building more advanced chatbot applications.

## Author
**Name:** Your Name  
**Project:** DATHEON Task 4  
**Technology:** Python 3
