# 🩺 MED GENIE  
### Your Intelligent AI Health Assistant with Secure Authentication  

<div align="center">

![GSSoC'25](https://img.shields.io/badge/GSSoC-2025-orange)
![Open Source](https://img.shields.io/badge/Open--Source-Yes-brightgreen)
![Live](https://img.shields.io/badge/Live-Website-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen)
![Authentication](https://img.shields.io/badge/Auth-JWT-green)
![Database](https://img.shields.io/badge/DB-SQLite%2FPostgreSQL-blue)
![Next.js](https://img.shields.io/badge/Next.js-15.2.3-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)
![AI Powered](https://img.shields.io/badge/AI-Powered-purple)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

> **🔐 Now featuring secure user authentication, personalized health profiles, and protected health data!**  
> **A revolutionary AI-powered health companion that makes medical guidance accessible through natural conversations.**
---

## 📑 Table of Contents  

- [🎯 What is Med-Genie?](#-what-is-med-genie)  
- [✨ Key Features](#-key-features)  
- [🎬 Demo & Screenshots](#-demo--screenshots)  
- [🏗️ Architecture & Tech Stack](#️-architecture--tech-stack)  
- [🚀 Quick Start](#-quick-start)  
- [🧑‍💻 Usage Guide](#-usage-guide)  
- [🔧 Development Setup](#-development-setup)  
- [🛣️ Roadmap](#️-roadmap)  
- [🤝 Contributing](#-contributing)  
- [📄 License](#-license)  

---

## 🎯 What is Med-Genie?  

**Med-Genie** is an intelligent AI health assistant designed to democratize access to medical information and emergency guidance. Built as part of **GirlScript Summer of Code 2025 (GSSoC'25)**, this open-source project bridges the gap between patients and healthcare information through **conversational AI**.  

### 🌟 Why Med-Genie?  
- ⚡ **Instant Access** – Get immediate health guidance without waiting  
- 💬 **Natural Conversations** – Chat in plain language (no jargon!)  
- 🔒 **Privacy-First** – No tracking or storage of your data  
- 🚨 **Emergency Ready** – Nearby hospitals & first-aid guidance  
- 🌍 **Always Available** – 24/7 health companion  

> 🛑 **Disclaimer**: Med-Genie provides **general health information only**. It is **not a replacement** for professional medical advice, diagnosis, or treatment.  

---

## ✨ Key Features  

### 🤖 Conversational AI Engine  
- Chat naturally about symptoms, treatments, or health concerns  
- Context-aware responses for better accuracy  

### 🚨 Emergency Assistance  
- Find nearby hospitals and clinics  
- Get **first-aid guidance** in emergencies  

### 🩺 Intelligent Symptom Checker  
- Describe your symptoms and get AI-powered condition suggestions  

### 🎤 Voice Input Support  
- Hands-free health queries with speech-to-text  

### 🌓 Adaptive Interface  
- Dark/Light mode support  

### 🔒 Privacy-First  
- **No data storage**  
- End-to-end encrypted communication  

## 🏗️ Architecture & Tech Stack  

### **Frontend**  
- **Next.js 15, React 18, TypeScript**  
- **Tailwind CSS, Radix UI, Framer Motion** (UI & animations)  

### **Backend & AI**  
- **Genkit AI Framework**  
- **Google Gemini AI** for natural language processing  
- **Prisma + PostgreSQL/SQLite** for database  

### **Other**  
- Deployment: **Vercel**  
- Voice Input: **Web Speech API**  
- Development: ESLint, PostCSS, TypeScript  

---

## 🚀 Quick Start  

### 🔧 For Developers  

#### Prerequisites  
- Node.js v18+  
- npm / yarn / pnpm  
- Git  

#### Installation  
```bash
# Clone repository
git clone https://github.com/ashutosh-engineer/med-genie.git
cd med-genie

# Install dependencies
npm install

# Setup environment
cp env.example .env.local

# Run development server
npm run dev
Access at: http://localhost:3000

🧑‍💻 Usage Guide
💬 Text Input
"I have a sore throat, what should I do?"

🎤 Voice Input
Click 🎤 and ask your health question.

🚨 Emergency
"Find hospitals near me"

🛣️ Roadmap
Feature	Description	Timeline	Priority
🔐 Advanced Auth	2FA, OAuth, password reset	Q1 2025	High
📱 Mobile Auth	Biometric login	Q1 2025	High
🧠 ML Diagnosis	AI-driven health prediction	Q2 2025	High
🌍 Multi-language	Hindi, Spanish, French, etc.	Q2 2025	High
📍 Location Services	Hospital & pharmacy finder	Q1 2025	High

🤝 Contributing
We welcome contributions!

Steps
Fork this repo

Create a branch: git checkout -b feature/amazing-feature

Commit changes: git commit -m "Add amazing feature"

Push branch: git push origin feature/amazing-feature

Open a Pull Request

📌 See Contributing.md

📄 License
Released under the MIT License.
© 2025 Med Genie — Built with ❤️ by Srijan Roy and teams
