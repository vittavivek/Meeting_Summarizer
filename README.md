# 🎧 AI-Powered Audio Summarizer

An intelligent web application that automatically converts meeting or lecture audio files into **concise, well-structured summaries**.  
Built with **Python, Flask, Whisper, Google Gemini API**, and **FFmpeg**, this system delivers real-time transcription and summarization through a clean, user-friendly web interface.

---

## 🚀 Features

- 🎙️ **Speech-to-Text Conversion:**  
  Leverages **OpenAI Whisper** to accurately transcribe audio files into text.  

- 🧠 **AI-Driven Summarization:**  
  Uses the **Google Gemini API** to extract key points, decisions, and action items from transcripts.  

- 🌐 **Flask-Powered Backend:**  
  Seamlessly manages audio uploads, transcription, and summarization processes.  

- ⚙️ **FFmpeg Integration:**  
  Automatically converts uploaded audio files into supported formats.  

- 💻 **Responsive Frontend:**  
  Built with **HTML, CSS, and JavaScript** for an intuitive and interactive experience.  

- ☁️ **Easy Cloud Deployment:**  
  Fully compatible with platforms like **Railway, Render, and Heroku** for quick hosting.

---

## 🧩 Tech Stack

| Component | Technology |
|------------|-------------|
| Backend | Python (Flask) |
| Frontend | HTML, CSS, JavaScript |
| Speech Recognition | OpenAI Whisper |
| NLP Model | Google Gemini API |
| Audio Processing | FFmpeg |

---

## 🏗️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/vittavivek/Meeting-summarizer.git
cd Meeting-Summarizer
```

### 2️⃣ Set Up a Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate       # For Windows
source venv/bin/activate    # For macOS/Linux
```

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Configure API Key
Replace your Google Gemini API key in the environment:
```bash
# Windows (PowerShell)
set GEMINI_API_KEY=your_google_gemini_api_key

# macOS/Linux
export GEMINI_API_KEY=your_google_gemini_api_key
```

### 5️⃣ Run the Application
```bash
python app.py
```

Open your browser and visit 👉 **http://127.0.0.1:5000/**

---

## 🧠 Example Output

**Input:**  
A 5-minute meeting audio discussing project timelines.  

**Output:**  
- **Key Decisions:** Project deadline extended to next quarter.  
- **Action Items:** Team to submit revised schedule by Friday.  
- **Summary:** Meeting focused on project delays and timeline adjustments.  

---

## 📂 Project Structure

```bash
audio-summarizer/
│
├── app.py                  # Flask app entry point
├── db.py                   # (Optional) Database integration
│
├── static/                 # CSS, JS, and assets
│   ├── style.css
│   └── script.js
│
├── templates/              # HTML templates
│   └── home.html
│
├── requirements.txt        # Dependencies
├── .env                    # Environment variables (API keys)
└── README.md               # Documentation
```

---

## 📬 Contact

**V.V.R. Vivek**  
📧 [vittavivek@gmail.com](mailto:vittavivek@gmail.com)  
📱 +91 96760 82987
