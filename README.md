# OpenCode Local Optimized Setup

This project uses a locally optimized configuration for **OpenCode**, featuring a custom "Architect" agent powered by the **Xiaomi MiMo V2** model via OpenRouter.

## 🧠 Configuration Overview

- **Model**: `xiaomi/mimo-v2-flash:free` (via OpenRouter)
- **Role**: "Senior Architect" with a dedicated system prompt.
- **Temperature**: `0.1` (Low temperature for precise code analysis and planning).
- **Context**: 262k tokens.
- **Tools**: Write, Edit, Bash enabled.

## 📂 File Structure

The configuration lives in the `.opencode` directory:

- `.opencode/opencode.json`: Main configuration defining the agent and model.
- `.opencode/prompts/architect.txt`: Custom system prompt for the Architect role.
- `.opencode/auth.json`: (Ignored via `.gitignore`) Stores your API keys locally.
- `AGENTS.md`: Long-term memory and context for the agents.

## 🚀 How to Run It

1.  **Open Terminal** in this directory.
2.  **Run:** `opencode`
3.  **Connect:**
    - Type `/connect`
    - Paste your OpenRouter API key when prompted.
    - This saves your key to `~/.local/share/opencode/auth.json` (or project local), strictly keeping it out of the repository.
4.  **Switch Agent:**
    - Press `Tab` inside the OpenCode interface until you see **"MiMo V2 (Project Architect)"**.

## 📝 Usage Tips

- The **Architect** agent is designed for high-level planning and complex refactoring.
- Use `AGENTS.md` to keep the agent updated on the current project status and architecture.
