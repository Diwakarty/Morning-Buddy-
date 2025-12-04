# ☀️ Morning Buddy — AI-Powered Daily Companion (Streamlit + Gemini)

Morning Buddy is a lightweight, intelligent morning dashboard that delivers:

* 🌤 **Human-friendly weather updates**
* 📰 **News summaries by interest**
* 🤖 **A personalized AI day planner**
* ✨ **A motivational morning quote + image**

Powered by:

* **Google Gemini (google-genai)**
* **OpenWeather API**
* **NewsAPI**
* **SerpAPI (local events + activities)**
* **Streamlit UI**

---

## 🚀 Features

### 🌤 Weather Report

* Fetches real-time weather for any city
* Gemini reformats raw weather JSON into human-readable text
* Converts Kelvin → °C
* Adds clothing + activity recommendations

---

### 📰 News by Interest

* Fetches top 5 articles for any topic
* Shows title, image, article source
* Gemini provides a concise AI summary for each article

---

### 🤖 Smart Day Planner

Uses Gemini + real-world data to generate:

* Morning → Afternoon → Evening itinerary
* Local events (via SerpAPI)
* Tourist attractions
* Weather-aware activity suggestions
* Direct event links

---

### ✨ Aesthetic Morning Experience

* Random motivational quote
* Random morning-themed Unsplash image

---

## 🛠 Tech Stack

* **Python**
* **Streamlit**
* **Google Gemini (google-genai)**
* **OpenWeather API**
* **NewsAPI**
* **SerpAPI (Google Events engine)**
* **dotenv**
* **requests**

---

## 📁 Project Structure

```
morning-buddy/
│── app.py
│── applications.py
│── requirements.txt
│── README.md
│── .env.example
└── assets/
    └── screenshots/
```

---

## ⚙️ Installation

Clone the repo:

```bash
git clone https://github.com/<your-username>/morning-buddy.git
cd morning-buddy
```

Create virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate      # macOS/Linux
# .venv\Scripts\activate       # Windows
```

Install requirements:

```bash
pip install -r requirements.txt
```

---

## 🔐 Environment Variables

Create a `.env` file in the project root:

```
GOOGLE_API_KEY=your_google_genai_key
OPENWEATHER_API_KEY=your_openweather_key
NEWSAPI_KEY=your_newsapi_key
SERPAPI_KEY=your_serpapi_key
```

Rename `.env.example` → `.env`.

---

## ▶️ Run the App

```
streamlit run app.py
```

App opens at:

```
http://localhost:8501
```

---

## 🏗 How It Works (Short)

* `app.py` → Streamlit UI + page routing
* `applications.py` → Weather, news, events, planner logic
* Gemini combines live data with prompt templates for:

  * Weather formatting
  * Article summarization
  * Day planning

---

## 🧾 .env.example

```
GOOGLE_API_KEY=
OPENWEATHER_API_KEY=
NEWSAPI_KEY=
SERPAPI_KEY=
```

---

Built with Streamlit, Gemini, and real-world APIs — enjoy your smarter mornings!

