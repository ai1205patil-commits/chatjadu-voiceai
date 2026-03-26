# ChatJadu VoiceAI 🎙️

> AI-powered multilingual voice calling platform built for Maharashtra SMEs and rural businesses.

## 🌍 Overview

ChatJadu VoiceAI is an open-source AI calling platform that enables small and medium businesses in Maharashtra, India to automate customer calls using regional language AI — including Marathi, Hindi, and English.

We are solving a real problem: 80% of Maharashtra SMEs cannot afford enterprise call center solutions. ChatJadu makes AI voice automation accessible to every small business owner.

## 🎯 Problem We Solve

- Small businesses in rural Maharashtra miss hundreds of customer calls daily
- No affordable multilingual AI calling solution exists for Marathi-speaking businesses
- Language barrier between English-only AI tools and local business owners

## ✨ Features

- 🗣️ Multilingual AI Voice Calls (Marathi / Hindi / English)
- 🤖 Gemini 2.0 Flash AI integration for natural conversations
- 📞 Automated inbound & outbound calling
- 📊 Real-time call analytics dashboard
- 🔌 Telephony provider integration (CallerDesk, Twilio)
- ⚡ Low-latency STT/TTS pipeline
- 🧠 Sarvam AI integration for Indian language processing

## 🏗️ Architecture

```
Frontend (Next.js) → Backend API (Node.js / Port 4000)
                           ↓
                   AI Engine (Python/FastAPI / Port 8000)
                           ↓
              Sarvam AI STT + Gemini 2.0 Flash LLM + TTS
                           ↓
                   Telephony Provider (CallerDesk)
```

## 🎯 Target Users

- Maharashtra SME owners (retail, agriculture, services)
- Rural business owners who speak Marathi
- Startups needing affordable AI calling automation

## 🌱 Impact

- Serving underserved Maharashtra SME market (50M+ potential users)
- Bridging the language gap in AI tooling for India
- Making enterprise-grade AI accessible at ₹0 entry cost

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js, React, TailwindCSS |
| Backend | Node.js, Express |
| AI Engine | Python, FastAPI |
| LLM | Google Gemini 2.0 Flash |
| STT/TTS | Sarvam AI |
| Telephony | CallerDesk |
| Deployment | Ubuntu VPS (Hostinger) |

## 🚀 How I Use Claude

- Building and debugging the AI conversation engine
- Designing multilingual prompt architecture
- Generating Marathi/Hindi language response templates
- Code reviews and architecture decisions
- Documentation and developer guides

## 👨‍💻 Developer

**Jeevan Patil (JK Bhau)**  
Founder & Developer — Maharashtra, India  
Building AI products for Bharat 🇮🇳

## 📄 License

MIT License — Open for contributions
