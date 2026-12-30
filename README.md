# Indian Weather & Cinema Agent

A specialized AI agent built with **LangChain**, **LangServe**, **FastAPI**, and **Google Gemini (`gemma-4-31b-it`)** that answers questions strictly about Indian weather and cinema.

## Tools Included
- `get_weather(city)` — Fetches real-time temperature and weather code using the Open-Meteo API.
- `search_movies(genre)` — Recommends Indian movies by genre (`sci-fi`, `comedy`, `action`).
- `change__to_f(temp_c)` — Converts temperature from Celsius to Fahrenheit.

## Setup & Run Locally

1. Clone the repository:
   git clone https://github.com/ajaybondu3/Langchain.git
   cd Langchain

2. Install dependencies:
   pip install -r requirements.txt

3. Set your Gemini API key (Windows):
   set GEMINI_API_KEY=your_api_key_here

4. Start the server:
   python app.py

5. Open in browser:
   - Playground: http://127.0.0.1:8000/agent/playground/
   - API Docs: http://127.0.0.1:8000/docs
