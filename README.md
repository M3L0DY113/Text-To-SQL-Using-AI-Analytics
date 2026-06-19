## 🤖 Text-to-SQL AI Data Analyst

A Python-based AI analytics project built and run in Jupyter Notebook. I connected Groq's LLaMA3 model to a Malaysian layoffs dataset, allowing users to ask questions in plain English — the pipeline automatically converts them into SQL queries, validates them, executes them, and renders bar charts from the results.

## 📦 Technologies

Python
Jupyter Notebook
Groq API (LLaMA3-3.3-70B)
LangChain & LangChain-Groq
SQLite (in-memory + file-based)
Pandas
Matplotlib


## ✨ Features

Text-to-SQL Engine: I type a plain English question — LLaMA3 converts it into a valid SQLite SELECT query automatically using schema-aware prompting.
SQL Validation Layer: Every generated query goes through a second AI call that checks and corrects the SQL before it runs, reducing errors from bad model output.
Safe SQL Execution: A safety check filters out dangerous keywords and validates that only known columns are referenced before any query touches the database.
Auto Chart Generation: If the result has numeric columns, a Matplotlib bar chart is automatically rendered — no manual plotting needed.
Interactive Q&A Loop: A live input loop lets me type any question and get instant results, making it feel like chatting with the data.
Persistent Database: The dataset is saved as a .db file so the database persists across sessions, not just in-memory.


🛠️ The Process
I started by loading the Malaysian layoffs dataset with Pandas, cleaning NULL values, and converting numeric columns to the correct data types. The cleaned data was then loaded into an in-memory SQLite database.
Next, I connected the Groq API and built the Text-to-SQL function. I designed the prompt to include the full table schema so LLaMA3 could generate accurate, context-aware queries — returning only raw SQL with no extra formatting.
I then added a second validation call that sends the generated SQL back to the AI to check and correct it. On top of that, I built a manual safety function that scans for dangerous keywords and unknown column names before executing anything.
After confirming the core pipeline worked, I added Matplotlib auto-visualisation — detecting numeric columns in query results and plotting bar charts automatically.
Finally, I built an interactive input loop so I could freely type any question and receive live results, and saved the database as a .db file for persistence.

## 📚 What I Learned
🔗 AI + SQL Integration:

Designed schema-aware prompts that guide LLaMA3 to produce accurate SQLite queries consistently.

🛡️ Two-Layer SQL Safety:

Built both an AI validation call and a manual keyword/column safety check — learning that AI output alone is not always reliable enough to run directly.

📊 Auto Visualisation:

Wrote logic to detect plottable results and generate bar charts automatically without any manual configuration per query.

💾 SQLite In-Memory vs File:

Learned the difference between in-memory databases (fast, session-only) and file-based .db databases (persistent across sessions), and implemented both.

🔁 Interactive Loop Design:

Built a real-time Q&A input loop that handles empty inputs, exit commands, and continuous querying gracefully.

## Overall Growth:

This project taught me how to connect AI to real data problems end-to-end — from cleaning raw data to building a reliable, validated AI pipeline that handles errors, corrects itself, and presents results clearly.

## 🚀 Example Questions

- Which industry had the highest number of layoffs?

- Show total layoffs by year.

- Which companies conducted the most layoffs?

- Compare layoffs between different states.

The system automatically converts these questions into SQL, validates the queries, executes them, and visualizes the results.

## ▶️ Running the Project

Clone or download the repository.

Run pip install pandas groq langchain langchain-groq matplotlib to install dependencies.

Add your Groq API key into the notebook.

Open TextToSQL.ipynb in Jupyter Notebook and run all cells.
