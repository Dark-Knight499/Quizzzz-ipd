# 🧠 AI Quiz Generator

A modern web application that uses AI to generate comprehensive quiz questions on any topic. Built with FastAPI and powered by Google's Gemini AI.

## ✨ Features

- 🎯 **Dynamic Question Generation**: Enter any topic and get comprehensive quiz questions
- 📚 **Subtopic Breakdown**: Automatically breaks topics into relevant subtopics
- 🎓 **Bloom's Taxonomy**: Questions aligned with cognitive learning levels
- 📊 **Multiple Difficulty Levels**: Questions ranging from basic to advanced
- 🎨 **Modern UI**: Clean, responsive interface with smooth animations
- 🔍 **Smart Filtering**: Filter questions by subtopic, difficulty, or Bloom level
- 💾 **Persistent Storage**: All generated quizzes are saved locally

## 🚀 Quick Start

### Prerequisites

- Python 3.9 or higher
- Google Gemini API key

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd atharva_ipd
   ```

2. **Install dependencies**
   ```bash
   pip install -e .
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   GOOGLE_API_KEY=your_google_api_key_here
   ```

4. **Run the application**
   ```bash
   cd src
   python app.py
   ```

5. **Open your browser**
   
   Navigate to: `http://localhost:8000`

## 📖 Usage

### Generating a Quiz

1. Enter a topic name (e.g., "Machine Learning", "World History", "Money and Banking")
2. Click "Generate Quiz"
3. Wait for the AI to create questions (this may take a minute)
4. View your generated questions!

### Viewing Questions

- Click on any topic card to view all generated questions
- Use filters to narrow down questions by:
  - Subtopic
  - Difficulty level (1-10)
  - Bloom's cognitive level

### Managing Topics

- View all generated topics on the home page
- Delete topics you no longer need
- Refresh the list to see newly generated content

## 🏗️ Project Structure

```
atharva_ipd/
├── src/
│   ├── app.py                          # FastAPI application
│   ├── dynamic_question_generation.py  # Question generation logic
│   ├── model.py                        # Pydantic models
│   └── templates/
│       ├── index.html                  # Home page
│       └── view_questions.html         # Questions view
├── generated_questions/                # Generated quiz storage
├── pyproject.toml                      # Dependencies
├── .env                                # Environment variables
└── README.md
```

## 🎨 Features in Detail

### Question Generation

The system generates questions with:
- **Unique IDs**: Each question has a unique identifier
- **Multiple Types**: Theoretical, Numerical, and Scenario-based questions
- **4 Options**: All questions are MCQs with exactly 4 options
- **Detailed Explanations**: Each answer includes a comprehensive explanation
- **Bloom Level Mapping**: Questions are categorized by cognitive complexity

### Bloom's Taxonomy Levels

Questions are automatically assigned cognitive levels:
- **Remember** (Difficulty 1-2): Basic recall
- **Understand** (Difficulty 3-4): Comprehension
- **Apply** (Difficulty 5-6): Application of concepts
- **Analyze** (Difficulty 7): Breaking down information
- **Evaluate** (Difficulty 8): Making judgments
- **Create** (Difficulty 9-10): Producing new content

## 🛠️ API Endpoints

- `GET /` - Home page
- `POST /generate-quiz` - Generate questions for a topic
- `GET /view-questions/{topic}` - View all questions for a topic
- `GET /topics` - List all generated topics
- `DELETE /topics/{topic}` - Delete a topic

## 🔧 Configuration

### Customizing Generation

Edit `dynamic_question_generation.py` to customize:
- Number of subtopics
- Questions per difficulty level
- Difficulty ranges
- Retry attempts for unique questions

### Styling

Edit the `<style>` sections in the HTML templates to customize:
- Color scheme (CSS variables in `:root`)
- Layout and spacing
- Animations and transitions

## 📝 Example Topics

Try generating quizzes for:
- 💰 Money and Banking
- 🤖 Machine Learning
- 🌍 Climate Change
- 📊 Data Structures
- 🧪 Organic Chemistry
- 📖 World Literature
- 💻 Web Development
- 🎨 Art History

## ⚠️ Important Notes

- Generation can take 1-3 minutes depending on the topic complexity
- Questions are stored locally in the `generated_questions` folder
- Each topic generates multiple subtopics with varying difficulty levels
- The system attempts to avoid duplicate questions

## 🤝 Contributing

Feel free to:
- Report bugs
- Suggest new features
- Improve documentation
- Enhance the UI/UX

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Built with [FastAPI](https://fastapi.tiangolo.com/)
- Powered by [Google Gemini AI](https://deepmind.google/technologies/gemini/)
- Uses [LangChain](https://www.langchain.com/) for AI orchestration

---

Made with ❤️ using AI • © 2025 Quiz Generator
