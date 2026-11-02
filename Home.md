Welcome to the Emris-AI-desktop wiki!
# Emris AI Desktop — Official Wiki

Welcome to the documentation for **Emris AI Desktop**, an ultra-lightweight AI workstation combining native Windows Edge WebView2, dynamic ReAct multi-agent orchestration, and localized virtual environment security.

---

## 🚀 Key Highlights
- **Ultra-Lightweight Architecture**: Python backend connected to a React/Tailwind frontend via `pywebview` / Edge WebView2, consuming `< 150 MB RAM` with a `~13 MB` binary footprint.
- **Dynamic ReAct Multi-Agent Pipeline**:
  - **Engineer Agent**: Autonomous plan synthesis and surgical file modifications.
  - **File Analyzer Agent**: Fast hybrid BM25 and cosine code chunk retrieval.
  - **Inspector Agent**: Real-time syntax validation, execution audit, and auto-patching.
  - **CLI Agent**: Sandboxed terminal command execution with user approval gates.
- **Live SSE Progressive Streaming**: Emits tool executions with real-time git-style line diff statistics (`+n`, `-m`).
- **Strict Virtualenv Isolation**: Automatically forces package installations and runs into isolated `.venv` directories to preserve host system integrity.

---

## 🛠️ Quick Start

### Installation
Download the latest Windows Installer `EmrisAI-Setup-vX.Y.Z.exe` from the [Releases](https://github.com/RahmatillaXudoyberdiyev/Emris-AI-desktop/releases) page.

### Running from Source
```bash
# 1. Clone repository
git clone https://github.com/RahmatillaXudoyberdiyev/Emris-AI-desktop.git
cd Emris-AI-desktop

# 2. Set up Python virtual environment
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

# 3. Build frontend bundle
npm --prefix frontend install
npm --prefix frontend run build

# 4. Launch Desktop Application
python backend/main.py
```

---

## 🔐 Security & Privacy
- **Local-First Storage**: SQLite sessions and configuration are kept locally in `%APPDATA%\EmrisAI`.
- **Private Reporting**: Supported via [GitHub Security Advisories](https://github.com/RahmatillaXudoyberdiyev/Emris-AI-desktop/security/advisories).