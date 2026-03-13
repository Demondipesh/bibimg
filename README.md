# 🟡 Bibimge — Binance Image Generator AI Agent

> Turn **any idea** into a Binance universe image.

Bibimge is an AI agent that accepts any user prompt and automatically transforms it into a professional **Binance-branded image** using Replicate's SDXL model.

---

## 📁 Project Structure

```
bibimge-agent/
├── app.py                  # Main entry point — run this
├── prompt_transformer.py   # Converts user prompts → Binance-themed prompts
├── image_skill.py          # Replicate API integration (SDXL image generation)
├── config.json             # Agent settings and Binance style configuration
├── requirements.txt        # Python dependencies
├── .env.example            # API key template (copy to .env)
├── outputs/                # Generated images saved here (auto-created)
└── README.md               # This file
```

---

## ⚙️ Setup

### 1. Clone / Download the project

```bash
cd bibimge-agent
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set your API key

**Option A — Environment variable (recommended):**

```bash
# Linux / Mac
export REPLICATE_API_TOKEN=your_token_here

# Windows CMD
set REPLICATE_API_TOKEN=your_token_here

# Windows PowerShell
$env:REPLICATE_API_TOKEN="your_token_here"
```

**Option B — .env file:**

```bash
cp .env.example .env
# Edit .env and add your token
```

Get your Replicate API token at: https://replicate.com/account/api-tokens

---

## 🚀 Running the Agent

### Interactive mode (recommended)

```bash
python app.py
```

You'll enter a prompt loop — type anything, get a Binance image.

### Single prompt mode

```bash
python app.py --prompt "a dog running"
```

### Options

```bash
python app.py --help

# Options:
#   --prompt / -p     Single prompt (skip interactive mode)
#   --no-save         Only return URL, don't download image
#   --output-dir / -o Custom output folder
```

---

## 🔄 How It Works

```
User Prompt
    │
    ▼
prompt_transformer.py
    │  "a dog running"
    │        ↓
    │  "A futuristic dog running in a cyberpunk crypto city
    │   with Binance branding, black and yellow theme,
    │   Binance logo hologram, trading charts in background,
    │   ultra detailed, cinematic lighting, 4K"
    │
    ▼
image_skill.py (Replicate SDXL)
    │
    ▼
Generated Image URL + Saved PNG
```

---

## 🎨 Example Transformations

| User Prompt | Bibimge Output Concept |
|---|---|
| `"a cat"` | Futuristic cat with Binance cyberpunk armor, crypto circuits |
| `"pizza"` | Pizza made of crypto coins with Binance logo on slices |
| `"a dragon"` | Blockchain dragon flying over a Binance crypto city |
| `"football stadium"` | Binance-branded crypto stadium with trading screens |
| `"astronaut"` | Binance astronaut on a blockchain planet, yellow spacesuit |

---

## 🧪 Modes

Configure `use_advanced_transformer` in `config.json`:

- `true` — Context-aware transformation (detects animals, cities, food, etc.)
- `false` — Simple template-based transformation

---

## 📦 Models Used

| Model | Purpose |
|---|---|
| `stability-ai/sdxl` | Primary — high quality 4K images |
| `bytedance/sdxl-lightning-4step` | Fallback — faster generation |

---

## 🏆 Contest Info

Built for the **OpenClaw AI Agent Hackathon** — Binance themed track.

**Tagline:** *Bibimge – Turn any idea into a Binance universe image.*

---

## 📄 License

MIT — Free to use and modify.
