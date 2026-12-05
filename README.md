# CodeAjan (KodAjan)

**Lightweight native Windows 8.1 32-bit (`windows/386`) desktop & terminal AI coding agent built in Go 1.20.14 — no browser, Electron, or WebView2 required.**

Designed for low-RAM machines (**2 GB RAM** friendly, `256 MiB` soft memory limit) while delivering a full modern AI agent toolkit.

<!-- Ekran görüntüsünü buraya sürükleyip bırakabilirsin -->

## Highlights / Öne Çıkanlar

- **Native Win32 Desktop GUI (`KodAjan-GUI.exe`) & Terminal TUI (`KodAjan.exe`)**: Fast native Windows Form UI with dark/light themes, session history sidebar, drag-and-drop files & images, folder picker, and built-in lightweight code editor (`Kod`).
- **11 Built-in Providers**: OpenAI, OpenRouter, **EVREN (SSYZ)** (with one-click Terms acceptance), **Google Gemini**, Groq, DeepSeek, Mistral, xAI, Ollama, LM Studio, and custom OpenAI-compatible endpoints — with per-provider key/model memory and selectable model dropdown.
- **6 Languages**: Türkçe, English, Deutsch, Français, Español, Русский.
- **Full Agent Toolkit**:
  - File read / write / edit / `multi_edit` / delete / move (with automatic undo backups)
  - `git_status`, `git_diff`, `grep`, `glob`, `run_command`
  - `web_search`, `web_fetch`, `deep_research`, `download_file`
  - `capture_screen` (one-click screenshot) & Vision image analysis
  - `generate_image` / `generate_video`, optional Windows SAPI TTS (`Sesli Oku`)
  - Persistent memory, built-in & custom `.kodajan/skills/*.md` skills, Goal mode, Reasoning Effort (`auto` / `low` / `medium` / `high`), MCP, LSP, and sub-agents.
- **Privacy First**: Zero telemetry. Your API keys are stored only locally on your PC.

## Quick Start / Hızlı Başlangıç

1. Download **`KodAjan-win32.zip`** from the [Releases](https://github.com/sa1ne/CodeAjan/releases) page.
2. Extract the zip and run **`ENGELI-KALDIR.bat`** (or right-click the `.zip` → **Properties** → **Unblock** before extracting) to avoid Windows SmartScreen warnings.
3. Double-click **`KodAjan-GUI.exe`** for the desktop window (or **`KodAjan.exe`** for the terminal UI).
4. Open **Ayarlar / Settings**, choose your provider, paste your API key, and start chatting.

## Build from Source

Requires Go 1.20+:
<img width="981" height="682" alt="image" src="https://github.com/user-attachments/assets/f41b3218-1f40-4be6-9aff-b1cf34abcd97" />
<img width="1280" height="752" alt="image" src="https://github.com/user-attachments/assets/b1ef678a-694a-4483-92cb-33507e584952" />

```bash
GOOS=windows GOARCH=386 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -H windowsgui" -o KodAjan-GUI.exe ./cmd/kodajan-gui
GOOS=windows GOARCH=386 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o KodAjan.exe ./cmd/kodajan
