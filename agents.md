# AGENTS.md

## Project Context
- **Project Name:** Xianyu Auto Reply (闲鱼自动回复工具).
- **Project Goal:** Automate customer service, message listening, and auto-replying for the Xianyu (闲鱼) platform.
- **Tech Stack Discovery:** Before proposing any code changes, read the root directory. If `requirements.txt` exists, assume a **Python** environment. If `package.json` exists, assume a **Node.js** environment. Adapt your commands accordingly.
- **Risk Control First:** This is an automation tool interacting with a strict platform. **Never** write loops without delays (e.g., `time.sleep` or `setTimeout`). Always simulate human-like intervals to avoid triggering Xianyu's anti-bot system and getting the account banned.

## Dev Environment & Setup Tips
- **Dependencies:** 
  - For Python: Use `pip install -r requirements.txt` (recommend using a virtual environment like `venv` or `conda`).
  - For Node.js: Use `npm install` or `pnpm install`.
- **Configuration:** Always check for template config files (e.g., `config.example.json`, `.env.example`, `config.yaml`). Instruct the user to copy them to the actual config file and fill in their specific Xianyu cookies/tokens before running. Do not hardcode credentials in scripts.
- **Platform Compatibility:** This tool needs to run locally. Ensure any path processing uses cross-platform libraries (`os.path` / `pathlib` in Python, or `path` in Node.js) so it works flawlessly on Windows/macOS.

## Testing & Execution Instructions
- **Dry Run Mode:** When modifying message-sending logic, always implement or use a "Dry Run" (mock) mode first. Print the generated reply to the console instead of actually firing the API request to Xianyu, to prevent spamming users during debugging.
- **Log Monitoring:** Extensive logging is required. Ensure every API request and response is logged. If an API returns an error code (e.g., token expired, rate limit exceeded), handle the exception gracefully rather than letting the script crash.
- **Execution:** Provide clear startup commands (e.g., `python main.py` or `npm start`) whenever asking the user to test the latest changes.

## Commit & PR Instructions
- **Title Format:** `[AutoReply] <Action>: <Description>` (e.g., `[AutoReply] Fix: handle expired cookie exception`).
- **Code Comments:** Since automation logic often relies on reverse-engineered endpoints or specific UI elements, heavily comment the *reasoning* behind specific API endpoints or CSS/XPath selectors.