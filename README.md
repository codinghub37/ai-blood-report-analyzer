# 🩸 AI Blood Report Analyzer

An AI-powered web application that analyzes blood test reports using Google's Gemini LLM. Users can upload a blood report through a Streamlit interface, and the application extracts key laboratory values, identifies abnormal parameters, and provides personalized health insights and diet recommendations.

---

## ✨ Features

- 📄 Upload blood reports
- 🤖 AI-powered blood report analysis using Google Gemini
- 🔍 Extract important laboratory values
- ⚠️ Detect abnormal blood parameters
- ❤️ Generate personalized health insights
- 🥗 Provide AI-based diet recommendations
- 🖥️ Interactive Streamlit web interface

---

## 🛠️ Tech Stack

- Python
- Streamlit
- Google Gemini API
- LangChain
- python-dotenv

---

## 📂 Project Structure

```
├── app.py                 # Streamlit application
├── blood_report.ipynb     # Development notebook
├── blood_work.txt         # Sample blood report
├── requirements.txt
├── .env
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/codinghub37/ai-blood-report-analyzer.git
```

### Move into the project folder

```bash
cd ai-blood-report-analyzer
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Create a `.env` file

```env
GOOGLE_API_KEY=your_api_key_here
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

---

## 🚀 How It Works

1. Upload a blood report.
2. Gemini extracts blood test values.
3. AI analyzes abnormal parameters.
4. Generates a health summary.
5. Provides personalized diet recommendations.

---

## 📷 Output

The application generates:

- Blood test analysis
- Health summary
- Abnormal parameter detection
- Personalized diet suggestions
- AI-generated recommendations

---

## 📌 Future Improvements

- PDF report upload
- Download analysis as PDF
- Health score dashboard
- Multi-language support
- Medical history tracking

