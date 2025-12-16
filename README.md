# 🎯 AI Quiz Game  
### Built & Developed by **Rao Samad**

An AI-powered Quiz Game built using **Streamlit**, **Google Gemini (LLM)** and **Pydantic**.  
This project dynamically generates quiz questions using AI and validates all responses using **Pydantic models** to ensure clean, structured, and error-free data.

---

## 🚀 Project Overview

The **AI Quiz Game** uses Google Gemini to generate intelligent quiz questions.  
Before showing any AI response to the user, it is **validated using Pydantic**, preventing crashes, wrong formats, or unexpected data.

The app includes:
- Secure API key verification
- User name input
- Interactive quiz UI
- Answer checking via button
- Score calculation
- Final result screen

---

## ✨ Key Features

- 🤖 AI-generated quiz questions (Google Gemini)
- ✅ **Pydantic validation** for AI responses
- 🎯 One-click answer selection
- 🔁 Check Answer → Next Question logic
- 📊 Final score & performance summary
- 🔐 Secure Google API key verification
- ⚡ Fast setup using **uv**
- 🧠 Streamlit session state management

---

## 🧱 Tech Stack

- **Python 3.10+**
- **Streamlit** – UI & frontend
- **Google Gemini (google-genai)** – AI model
- **Pydantic** – Data validation & type safety
- **uv** – Virtual environment & dependency manager
- **python-dotenv** – Environment variables

---

## 🧠 Why Pydantic Is Used?

Pydantic ensures:
- AI output is always in correct format
- No invalid questions or options
- Safe parsing of LLM responses
- Cleaner, maintainable code

### Example Pydantic Model
```python
from pydantic import BaseModel
from typing import List

class QuizQuestion(BaseModel):
    question: str
    options: List[str]
    correct_answer: int
# 1. Navigate to project folder / open in VS Code
cd ai-quiz-game

# 2. Create virtual environment
uv .venv

# 3. Activate virtual environment (Windows)
.venv\Scripts\activate

# 4. Install dependencies
uv add streamlit google-genai python-dotenv pydantic
# OR
uv sync

# 5. Create .env file and add your API key
GEMINI_API_KEY=your_api_key_here

# 6. Run the application
streamlit run main.py


