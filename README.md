# ⚓ DevDock

> **Turnkey Mobile Developer Environments for the Lightweight-Hardware Generation**

DevDock is an open-source platform that ships pre-configured, production-grade terminal environments optimized for tablets, Android/Termux setups, Chromebooks, and cloud shells.

---

## ⚡ Quick Start

### One-Line Universal Installer (Termux / Linux / macOS)

```bash
curl -fsSL https://raw.githubusercontent.com/devdock/devdock/main/scripts/install.sh | bash
```

Or install with a specific profile:

```bash
curl -fsSL https://raw.githubusercontent.com/devdock/devdock/main/scripts/install.sh | bash -s -- --profile=frontend
```

---

## 🛠 Core Features

- **Sub-5ms Shell Stack**: Starship prompt + Zsh lazy-loading optimized for ARM / mobile chips.
- **Android & Termux Touch Native**: Auto-configures extra-keys bar, touch-scrollable Tmux pane splits, and mobile keyboard ergonomics.
- ** Neovim Preset**: Pre-configured LazyVim setup with low memory overhead (<50MB RAM).
- **Profile Engine**: Instant switching between `fullstack`, `frontend`, `backend`, and `devops` toolchains.
- **DevDock Doctor**: Instant diagnostic check for missing dependencies and terminal health (`dock doctor`).

---

## 📦 Project Structure

```text
devdock/
├── cmd/
│   └── dock/              # DevDock Go CLI source (`main.go`)
├── profiles/              # Built-in profile configurations
│   └── fullstack/         # Starship, Tmux, Neovim presets
├── scripts/
│   └── install.sh         # Zero-dependency bash installer
├── web/                   # Interactive landing page & terminal playground
│   ├── index.html
│   ├── style.css
│   └── app.js
└── README.md
```

---

## 💻 CLI Commands

```bash
dock init [profile]   # Initialize a DevDock environment (default: fullstack)
dock doctor           # Run terminal health & toolchain diagnostics
dock profiles         # List all available developer profiles
dock status           # Show active environment status
dock sync             # Preview cloud sync for dotfiles & state
```

---

## 🌐 Web Application & Showcase

To preview the landing page locally:

```bash
cd web
npx serve .
# Or open web/index.html in your browser
```

---

## 📄 License

MIT License © 2026 DevDock
