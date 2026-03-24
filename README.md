# Ollama-Local-ChatUI

A simple local chatbot built using Ollama and Streamlit with streaming responses.

This project runs an AI model directly on your system and displays responses in real-time (token by token), similar to ChatGPT typing effect.

---

## What this project does

* Runs LLM locally using Ollama
* Streamlit-based chat interface
* Streaming responses (live typing effect)
* Maintains chat history using session state
* Works offline after model is downloaded

---

## Why I built this

After working with APIs like OpenRouter, I wanted to try running models locally.

Cloud models are powerful, but they depend on:

* API keys
* credits
* internet

With Ollama, everything runs on your machine.
This project helped me understand how local inference works and how to build a UI around it.

---

## Tech stack

* Python
* Streamlit
* Ollama
* (Optional) LangChain

---

## Setup

### 1. Install Ollama

Download from:
https://ollama.com

---

### 2. Pull a local model

```bash
ollama pull deepseek-r1:1.5b
```

(You can also try `llama3` or other models)

---

### 3. Install dependencies

```bash
pip install streamlit ollama
```

---

### 4. Run the app

```bash
streamlit run kimi.py
```

---

## How it works

* User enters a message
* Message is stored in session state
* Ollama streams response
* Tokens are displayed live in UI
* Final response is saved to history

---

## Example

Input:

```
hi
```

Output:

```
Hello! How can I assist you today?
```

---

## Common issue

### ❌ Error: unauthorized (401)

This happens if you try to use a cloud model like:

```
kimi-k2.5:cloud
```

👉 Ollama does NOT support cloud models
👉 Use local models like:

```
deepseek-r1:1.5b
```

---

## What I learned

* Difference between local and cloud models
* How streaming responses work
* Managing chat history in Streamlit
* Handling errors properly

---

## Future improvements

* Model switch option
* Better UI styling
* Chat export feature
* Voice input
