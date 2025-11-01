🧠 AI Article Summarizer
<div align="center"> <img src="https://github.com/adrianhajdin/project_ai_summarizer/assets/151519281/90267296-c133-4cb1-a27e-fe1a3aa522b9" alt="AI Summarizer Banner" /> <br /><br /> <div> <img src="https://img.shields.io/badge/-React_JS-black?style=for-the-badge&logoColor=white&logo=react&color=61DAFB" /> <img src="https://img.shields.io/badge/-TypeScript-black?style=for-the-badge&logoColor=white&logo=typescript&color=3178C6" /> <img src="https://img.shields.io/badge/-Redux_Toolkit-black?style=for-the-badge&logoColor=white&logo=redux&color=764ABC" /> <img src="https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=06B6D4" /> </div> <h3 align="center">Summarize articles instantly using AI ⚡</h3> <p align="center">Built for speed, simplicity, and efficiency — by <a href="https://github.com/SpikeHunter">SpikeHunter</a>.</p> </div>
🤖 Overview

AI Article Summarizer is a lightweight web app that turns long online articles into short, readable summaries using artificial intelligence.

It’s designed with a clean UI, efficient state management, and seamless user experience.
Whether you’re a student, researcher, or just want quick insights — this tool saves time and boosts productivity.

⚙️ Tech Stack

React.js — UI Framework

TypeScript — Type-safe development

Redux Toolkit Query — API state and caching

Tailwind CSS — Modern, responsive styling

🚀 Features

🧠 AI-powered article summaries — paste any article URL and get concise results

💾 Local history — view your previously summarized articles anytime

📋 Copy button — instantly copy summaries to your clipboard

⚡ Fast & responsive — optimized rendering and API performance

🎨 Clean UI — modern, minimal, and distraction-free

💻 Setup
Prerequisites

You’ll need:

Git

Node.js

npm

Clone & Install
git clone https://github.com/SpikeHunter/ai-article-summarizer.git
cd ai-article-summarizer
npm install

Environment Setup

Create a .env file in the root folder and add your RapidAPI key:

VITE_RAPID_API_ARTICLE_KEY=your_api_key_here

Run the App
npm run dev


Now open http://localhost:5173
 in your browser.

🧩 Example Styling (App.css)
<details> <summary>Click to view sample styles</summary>
@tailwind base;
@tailwind components;
@tailwind utilities;

.main {
  width: 100vw;
  min-height: 100vh;
  position: fixed;
  display: flex;
  justify-content: center;
  padding: 120px 24px 160px 24px;
  pointer-events: none;
}

.gradient {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 80px;
  opacity: 0.15;
  background-image: radial-gradient(
    at 27% 37%, hsla(215, 98%, 61%, 1),
    transparent 50%
  );
  filter: blur(100px) saturate(150%);
}

</details>
👤 About

Author: @SpikeHunter

Role: Front-end Developer & Cybersecurity Enthusiast

Building modern, fast, and practical web experiences with a focus on clean design and useful technology.

Made with ❤️ by SpikeHunter
