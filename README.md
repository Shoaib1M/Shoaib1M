# Shoaib Munavary

CS undergrad at NIT Rourkela (B.Tech, 2024–2028). I build full-stack web apps with machine learning inside them: React and Node or Flask on the front, PyTorch and scikit-learn underneath. I also like checking whether a model's results are real. When a number looks too good, I go and find out why.

- **Now:** just shipped [AI Clinic v2](https://github.com/Shoaib1M/AI-Clinic-v2), an adaptive intake agent ([live demo](https://ai-clinic-v2.onrender.com))
- **Previously:** IT Infrastructure & Automation Intern at Endress+Hauser, Mumbai (May–Jun 2026)
- **Certification:** IBM AI Engineering Professional Certificate
- **Looking for:** software engineering and ML internships

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EB5B2D?style=flat-square)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Featured projects

**[NewsChecker](https://github.com/Shoaib1M/NewsChecker_v2)**
Paste a claim or headline. NewsChecker searches live news, uses a DeBERTa-v3 NLI model to check whether each source supports or contradicts it, and returns an explanation with citations. Switching to the MNLI/FEVER/ANLI checkpoint raised stance accuracy from 0.61 to 0.91 on my test set.
`React 19` `Express 5` `FastAPI` `PyTorch` `Sentence-Transformers` `MongoDB` `Google OAuth`

**[AI Clinic v2](https://github.com/Shoaib1M/AI-Clinic-v2)** · [live demo](https://ai-clinic-v2.onrender.com) · [video](https://github.com/Shoaib1M/AI-Clinic-v2/blob/main/docs/demo/ai-clinic-v2-demo.mp4)
A clinic app whose patient intake is an AI agent. It asks the most informative next question (expected information gain over a calibrated XGBoost model trained on 1.3M DDXPlus patients), stops when it's confident, and flags emergencies with fixed rules, not the LLM. On 10,000 held-out patients it reaches 98.7% top-1 after 2.7 questions. I compared seven models: the best classifier (an MLP) wasn't the best agent, so XGBoost is served. Gemini writes doctor notes where every claim must cite the patient, and a tool-calling copilot answers questions. It rebuilds [AI-CLINIC v1](https://github.com/Shoaib1M/AI-CLINIC), whose original 97% accuracy turned out to come from a data-loading bug and leaked duplicate rows.
`FastAPI` `React 19` `TypeScript` `XGBoost` `ONNX Runtime` `PyTorch` `Gemini` `MongoDB Atlas` `Render`

**[StudyHabitat](https://github.com/Shoaib1M/StudyHabitat)** (formerly NightDesk) · [website](https://shoaib1m.github.io/StudyHabitat/) · [download for Windows](https://github.com/Shoaib1M/StudyHabitat/releases/latest)
A free study app for Windows: a Pomodoro focus timer that logs time per subject, an exam planner that works out how much to study each day, post-it to-dos, notes and research boards, coding contests from five platforms, screen-time tracking, and a pixel pet that is fed by the time you actually study. Everything stays on your laptop. It updates itself from GitHub releases and idles at about 0.1–0.3% of one CPU core.
`Electron` `JavaScript` `electron-updater` `GitHub Actions` `Google Calendar API` `Spotify API` `Todoist API`

### Other work

- [ML4E club website](https://github.com/AshwaniNITR/ML4EWeb1): team project, Next.js + TypeScript ([live](https://ml-4-e-web1.vercel.app))
- [NICU Hackathon](https://github.com/Shoaib1M/NICU_HACKATHON): full-stack app with an ML service ([live](https://nicu-hackathon.vercel.app))
- [GPT-Model](https://github.com/Shoaib1M/GPT-Model): chat app on the OpenAI and Gemini APIs
- [Breast cancer classification](https://github.com/Shoaib1M/Breast-Cancer-Classification-with-Logistic-Regression): logistic regression on the Wisconsin dataset with 10-fold cross-validation

### GitHub

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Shoaib1M&show_icons=true&hide_border=true&count_private=true&theme=default" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Shoaib1M&layout=compact&hide_border=true&langs_count=6" alt="Top languages" />
</p>
<img src="https://streak-stats.demolab.com?user=Shoaib1M&hide_border=true" alt="GitHub streak" />

### Contact

[shoaibmunavary@gmail.com](mailto:shoaibmunavary@gmail.com) · [LinkedIn](https://www.linkedin.com/in/shoaib-munavary-07612228b/)
