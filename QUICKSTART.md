# 🚀 Quick Start Guide

## Setup Instructions

### 1. Install Dependencies
```powershell
pip install -e .
```

This will install:
- FastAPI (web framework)
- Uvicorn (ASGI server)
- Jinja2 (templating)
- LangChain & Google Gemini AI
- All other required packages

### 2. Configure API Keys

Create a `.env` file in the root directory (`c:\Harsh\atharva_ipd\.env`):

```env
# For Google Gemini (default)
GOOGLE_API_KEY=your_google_api_key_here

# For OpenAI (if using OpenAI)
OPENAI_API_KEY=your_openai_api_key_here
```

**Note:** You can change the LLM provider in `src/dynamic_question_generation.py`:
```python
llm = get_llm(provider="openai", temperature=0.0)  # or "gemini" or "ollama"
```

### 3. Run the Application

```powershell
cd c:\Harsh\atharva_ipd\src
python app.py
```

Or use uvicorn directly:
```powershell
cd c:\Harsh\atharva_ipd\src
uvicorn app:app --reload --port 8000
```

### 4. Open in Browser

Navigate to: **http://localhost:8000**

---

## 📖 How to Use

### Generate a New Quiz

1. Click **"Generate New Quiz"** tab
2. Enter a topic (e.g., "Machine Learning", "World History")
3. Click **"Generate Quiz"**
4. Wait 1-3 minutes for AI to create questions
5. Automatically switches to "Previously Generated" section when done

### Take an Adaptive Quiz

1. Click **"Take Adaptive Quiz"** tab
2. Optionally select a specific topic (or choose "All Topics")
3. Click **"Start Adaptive Quiz"**
4. Answer questions one by one
5. The system adapts difficulty based on your performance:
   - ✅ Get questions right → Difficulty increases
   - ❌ Get questions wrong → Difficulty decreases
   - 🎯 Maintains optimal challenge level
6. Track your progress with live stats:
   - Questions answered
   - Correct answers
   - Accuracy percentage
   - Current streak
7. Complete the quiz or stop anytime
8. Results are saved in the `results/` folder

### View Previously Generated Quizzes

1. Click **"Previously Generated"** tab (default view)
2. Browse all your generated quizzes
3. Click **"View"** to see all questions for a topic
4. Use filters to narrow down questions:
   - Search by question text
   - Filter by subtopic
   - Filter by difficulty (1-10)
   - Filter by Bloom level (cognitive complexity)

### Manage Quizzes

- **View Questions**: Click the "👁️ View" button on any topic
- **Delete Quiz**: Click the "🗑️ Delete" button to remove a topic
- **Refresh List**: Click "🔄 Refresh" to update the list

---

## 🎨 Features

✨ **AI-Powered Generation**
- Creates unique, meaningful questions
- Covers multiple subtopics automatically
- Various difficulty levels (1-10)
- Aligned with Bloom's Taxonomy

🎯 **Adaptive Quiz Mode**
- Real-time difficulty adjustment
- Performance-based progression
- Mastery tracking per subtopic
- Streak monitoring
- Automatic topic/subtopic advancement
- Session logging for review

📚 **Smart Organization**
- Questions grouped by subtopic
- Multiple difficulty levels per subtopic
- Clear cognitive level mapping

🔍 **Advanced Filtering**
- Search questions by text
- Filter by subtopic, difficulty, bloom level
- Clear all filters with one click

💾 **Persistent Storage**
- All quizzes saved to `generated_questions/` folder
- Quiz results saved to `results/` folder
- Organized by topic → subtopic → difficulty
- JSON and CSV formats for easy processing

---

## 🛠️ Troubleshooting

### Import Errors
If you see import errors, make sure you're in the correct directory:
```powershell
cd c:\Harsh\atharva_ipd\src
```

### API Key Issues
- Make sure `.env` file exists in the root directory
- Check that your API key is valid
- Verify you're using the correct provider

### Port Already in Use
If port 8000 is busy, change the port:
```powershell
python app.py  # or
uvicorn app:app --reload --port 8001
```

### Questions Not Generating
- Check console for error messages
- Verify API key is set correctly
- Ensure you have internet connection
- Check API quotas/limits

---

## 📂 Project Structure

```
atharva_ipd/
├── src/
│   ├── app.py                          # FastAPI web application
│   ├── dynamic_question_generation.py  # AI question generation logic
│   ├── recommendation.py               # Adaptive quiz engine
│   ├── model.py                        # Pydantic data models
│   └── templates/
│       ├── index.html                  # Home page with 3 tabs
│       └── view_questions.html         # Question viewer with filters
├── generated_questions/                # Storage for generated quizzes
│   └── [Topic]/
│       └── [Subtopic]/
│           └── difficulty_[N]/
│               └── Q[N].json
├── results/                            # Quiz session results (CSV)
│   └── session_[timestamp].csv
├── .env                                # API keys (create this)
├── pyproject.toml                      # Dependencies
└── README.md                           # Documentation
```

---

## 💡 Example Topics to Try

- 💰 Money and Banking
- 🤖 Machine Learning
- 🧪 Organic Chemistry
- 🌍 Climate Change
- 📊 Data Structures and Algorithms
- 🎨 Renaissance Art
- 💻 Web Development Fundamentals
- 📖 Shakespeare's Plays

---

## 🎓 Understanding Bloom's Taxonomy Levels

Questions are categorized by cognitive complexity:

| Difficulty | Bloom Level | Description |
|------------|-------------|-------------|
| 1-2 | **Remember** | Basic recall of facts |
| 3-4 | **Understand** | Comprehension of concepts |
| 5-6 | **Apply** | Using knowledge in new situations |
| 7 | **Analyze** | Breaking down information |
| 8 | **Evaluate** | Making judgments |
| 9-10 | **Create** | Producing new content |

---

## 🧠 How the Adaptive Algorithm Works

The adaptive quiz engine adjusts difficulty in real-time based on your performance:

### Mastery Tracking
- Each topic/subtopic has a mastery score (0-100)
- Correct answer: +8 points
- Incorrect answer: -6 points

### Streak System
- Correct answers increase streak (+1)
- Incorrect answers decrease streak (-1)
- Streak of -3 or lower → Drop difficulty level
- Streak of +2 with 60+ mastery → Increase difficulty

### Progression Logic
1. **Within Same Difficulty**: Try unseen questions first
2. **Difficulty Complete**: Move to next difficulty level
3. **Subtopic Complete**: Advance to next subtopic
4. **Topic Complete**: Move to next topic
5. **All Complete**: Quiz ends with completion message

### Adaptive Features
- ⬆️ **Level Up**: Good performance → Harder questions
- ⬇️ **Level Down**: Multiple mistakes → Easier questions
- 🎯 **Optimal Challenge**: Maintains flow state
- 📊 **Real-time Stats**: Track progress live

---

## 🔄 Switching LLM Providers

Edit `src/dynamic_question_generation.py`:

### Use Google Gemini (Default)
```python
llm = get_llm(provider="gemini", temperature=0.0)
```

### Use OpenAI
```python
llm = get_llm(provider="openai", temperature=0.0)
```

### Use Ollama (Local)
```python
llm = get_llm(provider="ollama", temperature=0.0)
```

---

Made with ❤️ using AI
