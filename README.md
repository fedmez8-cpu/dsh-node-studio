# DSH Node Studio

A visual node-based workflow editor plugin for **DeepSeek Harness (DSH)** to build multi-step AI pipelines, chain LLM agents, and export results.

<img width="1362" height="817" alt="image" src="https://github.com/user-attachments/assets/6ae3d541-89b1-47d0-9b3d-91d66f3b8089" />
<img width="1340" height="898" alt="image" src="https://github.com/user-attachments/assets/499f5545-c05c-44fc-8c71-63f7b07fc49c" />
<img width="1474" height="946" alt="Снимок экрана (80)" src="https://github.com/user-attachments/assets/d6ce5bba-d108-4adb-991e-85a2ffa96e18" />
<img width="1214" height="787" alt="image" src="https://github.com/user-attachments/assets/87f9ab9f-b999-4d2b-a81c-73af59e8f71b" />





## Key Features

- **Multi-Project Workspaces**: Create, rename, switch between, and delete independent mini-project boards (`Мини-проект 1`, `2`, etc.) with automatic persistence to both local storage and disk.
- **Four Node Types**:
  - **Input (`+ Ввод`)**: Direct text input nodes for prompts, world-building notes, or data snippets.
  - **Project File (`+ Файл`)**: Read local `.md`, `.txt`, `.json`, `.js`, `.py`, and other text files directly from your project folder with a one-click refresh button (`Обн.`).
  - **LLM Agent (`+ LLM`)**: Connect any configured provider and model in DSH, adjust temperature (`0.0` – `1.8`), and define custom system prompts.
  - **Pass-Through Output (`+ Вывод`)**: Combine results from one or multiple upstream nodes, edit generated drafts manually mid-pipeline via its output port (Human-in-the-Loop), view live character/word counts, copy text with one click, auto-save to `.md` files, or send outputs directly to a new DSH chat session.
- **Built-in & Custom Skills Library**: Choose from 5 built-in role presets directly inside any LLM node, save your own system prompts as reusable skills (`+`), delete custom presets, or export/import skills as `.json` and `.md` files.
- **Graph Export & Import (`.json`)**: Export any board—including all nodes, connections, model settings, prompts, and viewport state—to a portable `.json` file, and import saved graphs back as new boards with one click.
- **Interactive Canvas & Controls**:
  - Smooth pan (`Space + Drag` or middle-click drag) and zoom (`Mouse Wheel` centered on cursor).
  - Multi-node box selection (`Left-click drag` on canvas) and `Ctrl/Shift + Click` toggling.
  - Full keyboard shortcuts: `Ctrl+C` / `Ctrl+V` (copy/paste nodes with internal connections), `Ctrl+A` (select all), `Ctrl+Z` / `Ctrl+Y` (undo/redo history), `Delete` / `Backspace` (remove selected), and `Esc` (clear selection).
  - Resizable node cards (drag the bottom-right corner handle), collapsible node bars (`▼` / `▶`), and editable node titles (`Double-click` on header).
- **Flexible Execution & Abort Controls**: Run the entire pipeline (`Run Graph`), run an individual LLM node and its directly connected output (`▶` in node header) without auto-triggering downstream agents, or halt execution at any moment (`Stop` / `■`).
- **Multilingual UI**: Automatically adapts to Russian, English, and Chinese based on your DSH locale.

## Installation

1. Clone or download this repository into a local folder (e.g., `dsh-node-studio`).
2. Install dependencies inside the plugin directory:
   ```bash
   npm install
   ```
3. Link or register the plugin in your **DeepSeek Harness** instance (via `cordis.patch.yml` or DSH Plugin Manager) and restart DSH.
4. Open **Node Studio** from the left sidebar navigation panel.

## API Keys & Providers

**DSH Node Studio** automatically reads your API keys and provider endpoints directly from DeepSeek Harness global settings (`~/.dsh/.credentials.yaml` and `cordis.patch.yml`). No manual key configuration is required.

- **Supported out of the box**: Official DeepSeek API, OpenRouter, custom OpenAI-compatible relays (e.g. `router-ai`), and local models (Ollama / LM Studio).
- **Note on DeepSeek Web Account**: Models under `DeepSeek Account` (`deepseek-account`) use browser session auth and work only in standard DSH chats; in Node Studio, select models under `DeepSeek` or your configured API provider.
- **Optional fallback**: If needed, custom keys can still be placed in `~/.dsh/node-studio-keys.json` (persistent across plugin updates).



## Usage & Controls

- **Connect Nodes**: Click the blue output port on the right side of a source node, then click the green input port on the left side of a target node.
- **Disconnect Nodes**: Click directly on any connecting curve to remove it.
- **Human-in-the-Loop Editing**: Place an `Output` node between two LLM agents, click `▶` on the first LLM node, edit the resulting text inside the `Output` node, and click `▶` on the next LLM node to continue.
- **Skills & Presets**: Use the dropdown above `System Prompt` in any LLM node to apply a preset, `+` to save the current prompt as a custom skill, and `Exp` / `Imp` to share or load `.skill.json` and `.md` files.
- **Backup & Share Boards**: Click `Export` in the top toolbar to download the current board as a `.json` file, or `Import` to load a saved graph as a new project tab.

## License

MIT

[![dsh.so risk](https://cdn.dsh.so/badge/dsh-node-studio.svg)](https://www.dsh.so/artifact/dsh-node-studio/?ref=badge)
[![dsh.so install · dsh 0.2.2-rc.5](https://cdn.dsh.so/badge/install/dsh-node-studio@0.2.2-rc.5.svg)](https://www.dsh.so/artifact/dsh-node-studio/?ref=badge-install)
[![dsh.so install · dsh 0.2.3-alpha.4](https://cdn.dsh.so/badge/install/dsh-node-studio@0.2.3-alpha.4.svg)](https://www.dsh.so/artifact/dsh-node-studio/?ref=badge-install)
[![dsh.so install · dsh 0.3.0-rc.2](https://cdn.dsh.so/badge/install/dsh-node-studio@0.3.0-rc.2.svg)](https://www.dsh.so/artifact/dsh-node-studio/?ref=badge-install)
