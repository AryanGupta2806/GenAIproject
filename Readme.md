# AI Research Analyst Assistant 🤖

## About the Project

AI Research Analyst Assistant is a Generative AI project built using **LangChain** and **Groq's Llama 3.3 70B model**.

The main purpose of this project is to create an AI assistant that can explain any given topic in a clear, accurate, and concise way. The assistant is designed to behave like a **Senior Research Analyst with 20 years of experience**, providing professional and meaningful answers instead of generic AI responses.

This project demonstrates how Large Language Models (LLMs) can be integrated into real applications using LangChain and prompt engineering techniques.

---

## Project Overview

In this project, the user enters any topic they want to understand. The topic is passed to a custom prompt template that defines the role and behavior of the AI.

The AI is instructed to:

- Provide only the required information
- Avoid unnecessary introductions
- Give direct and factual answers
- Keep responses short and easy to understand
- Use proper formatting when explaining multiple concepts

After processing the prompt, LangChain sends the request to the Groq Llama model and returns the final response.

The complete workflow:

```
User Input
     |
     ↓
Custom Prompt Template
     |
     ↓
Groq Llama 3.3 Model
     |
     ↓
Output Parser
     |
     ↓
AI Generated Response
```

---

## Technologies Used

### Python
Used as the main programming language for building the application.

### LangChain
Used to connect the application with the Large Language Model and create an AI workflow.

### Groq API
Used for fast and efficient LLM inference.

### Llama 3.3 70B Versatile
The AI model responsible for generating intelligent responses.

### python-dotenv
Used to securely load API keys from environment variables.

---

## Project Structure

```
AI-Research-Analyst/
│
├── module_01.py
│
├── .env
│
└── README.md
```

### module_01.py

Contains the complete implementation of the AI assistant including:
- Loading environment variables
- Creating the LLM connection
- Designing the prompt
- Creating the LangChain pipeline
- Generating responses

### .env

Stores the Groq API key securely.

Example:

```
GROQ_API_KEY=your_api_key_here
```

---

## Installation and Setup

Clone the repository:

```bash
git clone <repository-url>
```

Move into the project directory:

```bash
cd AI-Research-Analyst
```

Install the required libraries:

```bash
pip install langchain
pip install langchain-core
pip install langchain-groq
pip install python-dotenv
```

---

## Running the Project

After installing all dependencies, run:

```bash
python3 module_01.py
```

The program will ask:

```
Enter the topic:
```

Example:

```
Enter the topic: Artificial Intelligence
```

The AI will generate a concise explanation of the topic.

---

## How the Code Works

### Loading API Key

The project uses:

```python
load_dotenv()
```

to load the Groq API key from the `.env` file.

---

### Connecting with the AI Model

The application creates a connection with Groq's Llama model:

```python
ChatGroq(
model="llama-3.3-70b-versatile"
)
```

This allows the application to send prompts and receive AI-generated responses.

---

### Prompt Engineering

A custom system prompt is created to define the behavior of the AI.

The AI is given the role of:

```
Senior Research Analyst with 20 years of experience
```

This helps control the response quality and makes the output more structured.

---

### LangChain Pipeline

The project uses LangChain Expression Language:

```python
prompt | llm | StrOutputParser()
```

This creates a chain where:

1. The prompt formats the user input
2. The LLM generates the response
3. The output parser converts it into readable text

---

## Example Output

Input:

```
Explain Artificial Intelligence
```

Output:

```
Artificial Intelligence is a branch of computer science that focuses on creating systems capable of performing tasks that normally require human intelligence, such as learning, reasoning, and decision making.
```

---

## Future Improvements

This project can be improved further by adding:

- Real-time web search integration
- PDF and document analysis
- Chat history and memory
- Voice-based interaction
- React-based user interface
- Deployment as an online AI assistant

---

## Conclusion

AI Research Analyst Assistant is a simple but powerful demonstration of how Generative AI applications can be created using LLMs, LangChain, and prompt engineering.

This project provides a foundation for building more advanced AI assistants capable of solving real-world problems.