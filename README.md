# Smart Code Review Assistant (SCRA)

SCRA is an AI-powered code review assistant that combines deterministic static analysis ( Ruff, Bandit, custom secret scanner, dependency audit) with advanced LLM feedback (NVIDIA NIM or Anthropic Claude) to generate unified code review reports.

---

## ⚙️ System Requirements & Native Dependencies

The PDF report generation module in this application uses **WeasyPrint**, which compiles HTML/CSS reports into PDFs. WeasyPrint requires native system-level libraries for graphics rendering (Cairo) and text layout (Pango). These cannot be installed via python/pip and must be present on your host operating system.

### 🐧 Debian / Ubuntu
Install the required packages using `apt`:
```bash
sudo apt-get update && sudo apt-get install -y \
    libpango-1.0-0 \
    libharfbuzz0b \
    libpangoft2-1.0-0 \
    libpangocairo-1.0-0
```

### 🍎 macOS
Install using `Homebrew`:
```bash
brew install cairo pango gdk-pixbuf libffi
```

### 🪟 Windows (WSL Recommended)
Running WeasyPrint natively on Windows can be unreliable due to native path bindings for GTK/Cairo. **Using Windows Subsystem for Linux (WSL) is highly recommended:**

1. Install WSL (Ubuntu):
   ```powershell
   wsl --install
   ```
2. Open the WSL terminal and follow the **Debian/Ubuntu** setup instructions above.

*If you must run natively on Windows, you will need to download and install a Windows GTK3 build (e.g. from gvsbuild) and manually append its `/bin` directory to your user/system `PATH` environment variable.*
