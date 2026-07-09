# 🛡️ AI Scam Shield

<p align="center">
  <img src="https://img.shields.io/badge/AI-scam%20detection-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/stack-Python%20%2B%20JS-web?style=flat-square" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" />
</p>

**AI Scam Shield** is a multi-modal scam & fraud detection system that analyses several attack surfaces and flags likely scams in real time.

## 🔍 What it detects

- **Screenshot scam analysis** — vision-based review of suspicious images / chat screenshots
- **Scam message detection** — text classification of SMS, chat, and email content
- **URL phishing detection** — link reputation & heuristic checks
- **UPI fraud detection** — patterns around fake payment requests / QR scams

## 🧱 Architecture

```
backend/    # API + detection logic (Python)
frontend/   # Web UI (JavaScript)
```

## 🚀 Getting Started

```bash
# Backend
cd backend
pip install -r requirements.txt      # adjust to your setup
python app.py                        # or the framework entry point

# Frontend
cd frontend
npm install
npm run dev
```

> Configuration (API keys, model endpoints) belongs in a local `.env` — keep secrets out of the repo.

## 🤝 Contributing

PRs welcome. Fork → branch → commit → open a Pull Request.

## 📄 License

MIT.
