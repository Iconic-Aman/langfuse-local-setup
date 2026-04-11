# 🔍 LLM Tracing with Langfuse — A Complete Beginner's Guide

> **What is Langfuse?**  
> Langfuse is an **open-source observability platform for LLM applications**. It lets you see exactly what prompts were sent to your model, what the model replied, how many tokens were used, how long it took, and the estimated cost — all in a beautiful dashboard. Think of it like Google Analytics, but for your AI chat app.


![Langfuse Dashboard](langfuse.png)

---

## 📋 Prerequisites

Before starting, make sure you have the following installed:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) — to run Langfuse locally
- Python 3.10+ with `pip`
- A working LLM chat script (like the one at the end of this guide)

---

## 🏗️ Part 1: Deploy Langfuse Locally with Docker

### Step 1: Get the Docker Compose File

You don't need to clone the entire Langfuse repo. Just download the official `docker-compose.yml` directly from the Langfuse GitHub repository:

**🔗 Official file:** [https://github.com/langfuse/langfuse/blob/main/docker-compose.yml](https://github.com/langfuse/langfuse/blob/main/docker-compose.yml)

To download it in one command, run this in your terminal inside a new folder (e.g. `langfuse/`):

```bash
# Linux / macOS
curl -o docker-compose.yml https://raw.githubusercontent.com/langfuse/langfuse/main/docker-compose.yml

# Windows (PowerShell)
Invoke-WebRequest -Uri https://raw.githubusercontent.com/langfuse/langfuse/main/docker-compose.yml -OutFile docker-compose.yml
```

> [!NOTE]
> By downloading directly from GitHub instead of copy-pasting, you always get the **latest official version** maintained by the Langfuse team.

### Step 2: Start Langfuse

Open a terminal in the folder that contains the `docker-compose.yml` file and run:

```bash
docker-compose up -d
```

This will pull all the required Docker images and start the following services in the background:

| Service | Purpose |
|---|---|
| `langfuse-web` | The web UI you visit in your browser |
| `langfuse-worker` | Background worker that processes incoming traces |
| `postgres` | Primary database (stores users, projects, settings) |
| `clickhouse` | Analytical database (stores traces, token counts, costs) |
| `minio` | S3-compatible storage (stores large payloads and media) |
| `redis` | Cache and ingestion queue |

> ⚠️ Wait about **15–30 seconds** for the health checks to pass and all containers to settle before proceeding.

You can verify everything is running:
```bash
docker ps
```

All 6 containers should show `healthy` or `Up`.

---

## 🔑 Part 2: Set Up Your Account & Get API Keys

### Step 3: Open the Langfuse Dashboard

Open your browser and navigate to:

```
http://localhost:3000
```

### Step 4: Create Your Account

On the landing page, click **Sign Up** and create a local account with any email and password you choose. These are stored only on your local machine.

### Step 5: Create an Organization and Project

After logging in:

1. You'll be prompted to create an **Organization** — give it any name (e.g., `My AI Lab`).
2. Then create a **Project** inside it — (e.g., `LLM Chat Test`).

### Step 6: Generate API Keys

1. Inside your project, go to **Settings** (gear icon in the left sidebar).
2. Click on **API Keys**.
3. Click **+ Create new API key**.
4. You will be shown a **Public Key** (`pk-lf-...`) and a **Secret Key** (`sk-lf-...`).

> ⚠️ **Copy both keys immediately!** The Secret Key is only shown once.

### Step 7: Add Keys to Your `.env` File

Open your project's `.env` file and add the three Langfuse variables:

```env
LANGFUSE_PUBLIC_KEY="pk-lf-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
LANGFUSE_SECRET_KEY="sk-lf-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
LANGFUSE_HOST="http://localhost:3000"
```

---

## 🐍 Part 3: Instrument Your Python LLM Code

### Step 8: Install the Langfuse Package

```bash
pip install langfuse
```

### Step 9: Your Baseline LLM Chat Code (No Tracing)

Let's say you have this simple chat loop that talks to a Gemini model via LangChain:

```python
import os
from dotenv import load_dotenv, find_dotenv
from langchain.chat_models import init_chat_model

load_dotenv(find_dotenv())

def main():
    llm = init_chat_model(
        model_provider="google_genai",
        model=os.getenv('GEMINI_MODEL'),
        google_api_key=os.getenv("GEMINI_API_KEY")
    )

    print("Type 'exit' to stop.\n")

    while True:
        user_input = input("Human: ")

        if user_input.lower() in ["exit", "quit"]:
            break
        if not user_input.strip():
            continue

        response = llm.invoke(user_input)

        print(f"Bot: {response.content}\n")

if __name__ == "__main__":
    main()
```

### Step 10: Add Langfuse Tracing (3 Changes Only)

Here are the **exact 3 changes** you need to make to your code above. Each change is labelled clearly:

#### ➕ Change 1: Import the Langfuse Callback at the top

```python
# ADD THIS IMPORT
from langfuse.callback import CallbackHandler
```

#### ➕ Change 2: Initialize the handler inside `main()`

Add this line right before your `while True:` loop:

```python
    # ADD THIS: creates the Langfuse listener
    langfuse_handler = CallbackHandler()
```

> This automatically reads your `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, and `LANGFUSE_HOST` from the `.env` file. No extra configuration needed.

#### ➕ Change 3: Pass the handler into `.invoke()`

Change your plain invoke call:

```python
# BEFORE (no tracing)
response = llm.invoke(user_input)

# AFTER (with Langfuse tracing)
response = llm.invoke(
    user_input,
    config={"callbacks": [langfuse_handler]}
)

# ADD THIS: Ensures the trace is sent immediately before the next input prompt
langfuse_handler.flush()
```

### Step 11: The Complete Traced Code

Here is the final file with all three changes applied:

```python
import os
from dotenv import load_dotenv, find_dotenv
from langchain.chat_models import init_chat_model
from langfuse.callback import CallbackHandler  # ✅ CHANGE 1

load_dotenv(find_dotenv())

def main():
    llm = init_chat_model(
        model_provider="google_genai",
        model=os.getenv('GEMINI_MODEL'),
        google_api_key=os.getenv("GEMINI_API_KEY")
    )

    langfuse_handler = CallbackHandler()  # ✅ CHANGE 2

    print("Type 'exit' to stop.\n")

    while True:
        user_input = input("Human: ")

        if user_input.lower() in ["exit", "quit"]:
            break
        if not user_input.strip():
            continue

        response = llm.invoke(              # ✅ CHANGE 3
            user_input,
            config={"callbacks": [langfuse_handler]}
        )
        langfuse_handler.flush()            # ✅ Send immediately

        print(f"Bot: {response.content}\n")

if __name__ == "__main__":
    main()
```

---

## 📊 Part 4: View Your Traces in the Dashboard

### Step 12: Run Your Script and Ask Questions

```bash
python code.py
```

Type a few questions. After each reply, Langfuse will log a trace in the background.

### Step 13: Open the Dashboard and Explore

Navigate to `http://localhost:3000` and click on **Traces** in the left sidebar.

Each row in the table represents one conversation turn. Click on any row to see:

| Section | What You See |
|---|---|
| **Input** | The exact message you typed |
| **Output** | The exact response the LLM gave |
| **Model** | Which model was used (e.g., `gemini-2.5-flash`) |
| **Latency** | How many milliseconds the LLM took to respond |
| **Prompt Tokens** | Tokens used by your input |
| **Completion Tokens** | Tokens used by the LLM's output |
| **Total Tokens** | Sum of both above |
| **Estimated Cost** | Approximate USD cost for that single LLM call |

---

## 🧠 Understanding What Langfuse Captures

```
Your Terminal (user types)
        │
        ▼
   llm.invoke()   ← Langchain intercepts this
        │
        ├──── Sends prompt → Gemini API
        │
        │     Gemini replies with response + usage metadata
        │
        ├──── Sends trace to Langfuse Worker → ClickHouse DB
        │
        ▼
   response printed
        │
        ▼
langfuse_handler.flush()  ← Force-sends any buffered traces
```

Langfuse captures all of this **without changing any of your core logic** — it sits as a silent observer on the side via the `callbacks` mechanism in Langchain.

---

## 🛑 Stopping Langfuse

When you're done testing, stop all the containers with:

```bash
docker-compose down
```

Your data (traces, accounts, projects) will be **preserved** in Docker volumes and will be available the next time you run `docker-compose up -d`.

To completely wipe everything (including all data):

```bash
docker-compose down -v
```

---

## ✅ Summary Checklist

- [ ] Docker Desktop is running
- [ ] `docker-compose up -d` started all 6 containers
- [ ] Created an account at `http://localhost:3000`
- [ ] Created an Organization and Project
- [ ] Generated and copied the API Keys
- [ ] Added `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST` to `.env`
- [ ] Installed `langfuse` via pip
- [ ] Added the 3-line Langfuse integration to your Python code
- [ ] Ran the script, asked questions, and verified traces appear on the dashboard
