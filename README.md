# BlindBench

A private, browser-only, blind LLM evaluation lab for comparing open and open-weight models through OpenRouter.

## Purpose
BlindBench is an evaluation operating system designed to help you run disciplined, repeatable, and bias-resistant model evaluations. The goal is to answer: "Which model should I use for this type of work, under this cost, speed, quality, and reliability constraint?" 

By running the same prompt against multiple models anonymously and voting for the best response before seeing their identities, you can build an objective leaderboard based entirely on your specific tasks.

## How to Run
1. Open the `index.html` file directly in any modern web browser.
   - On Mac: Double-click `index.html` or run `open index.html` in your terminal.
2. No backend setup, npm installations, or environment variables are required. 

## ⚠️ Security Warning & API Key Safety
**Never commit your API keys.**

This application uses the OpenRouter API to fetch models and run completions. To keep this project simple and portable, it does **not** use a backend.
- You must paste your OpenRouter API key into the Settings screen at runtime.
- **Do not hardcode** your key in the HTML or JS files.
- **Do not add** your key to this README.
- **Do not include** your key in screenshots.

Your API key is stored securely in your browser's `sessionStorage` (which clears when you close the tab) to minimize risk. However, because it is a client-side app, the key is exposed to your local browser session. Keep this repository private and secure.

## Features
- **Blind Arena Evaluation**: Compare 2–5 models simultaneously. Identities hidden until you vote.
- **Live Streaming** (optional): Stream tokens as they arrive — with a warning that this can bias votes toward faster/wordier models.
- **Per-card Retry**: If a model errors, retry just that one without rerunning the whole test.
- **LLM-as-Judge**: Pick a judge model in Settings and let it cast an automated blind vote (⚖️ Auto-Judge button or `J` shortcut).
- **Dynamic Model Selection**: Fetches the latest available models from OpenRouter; auto-tagged by capability (Coding/Reasoning/Vision/etc.).
- **Local Leaderboard**: Elo ratings updated head-to-head across all matches.
- **Task-to-Model Recommendations**: Analytics surfaces the best model per category by win rate.
- **History Drill-down**: Click any past test to view full prompts, system prompts, settings, and rendered responses.
- **Search + Filter History**: By prompt text, category, or model. Delete individual entries.
- **CSV Export** of every evaluation row (model, latency, words, cost, outcome).
- **Budget Cap**: Set a USD cap in Settings; get a warning before any run that would exceed it.
- **Spending Tracker**: Lifetime spend visible in Settings and Analytics.
- **Rich Markdown Rendering**: Headings, tables, blockquotes, nested lists, links, strikethrough, code blocks.
- **Keyboard Shortcuts**: `1`–`5` vote candidate · `T` tie · `F` both failed · `J` auto-judge · `Enter` reveal · `R` reset.
- **API Key Persistence (opt-in)**: Choose session-only (default) or persistent (`localStorage`) with a clear warning.
- **Data Portability**: Export/import the whole state as JSON.

## Known Limitations
- Failed responses can be retried individually; the test continues without them otherwise.
- Browser CORS and storage limits apply (no backend).
- Persistent-key mode trades security for convenience — only enable on a trusted machine.

## Future Hardening
1. **Local Proxy** to keep the OpenRouter key fully server-side.
2. **SQLite/Postgres** persistence for scale.
3. **Multi-rater** workflows and per-evaluator leaderboards.
4. **Ollama / local LLM** support alongside OpenRouter.
