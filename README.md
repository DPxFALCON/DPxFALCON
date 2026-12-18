# Hey, I'm Dev 👋

**AI Engineer and Full Stack Developer** building local LLM systems, drone computer vision and production web apps used by real customers. MSc in AI and Robotics.

🎓 MSc Artificial Intelligence & Robotics, University of Hertfordshire, UK  
🛒 Built and run [phoneandvapegalaxy.com](https://phoneandvapegalaxy.com), a live retail loyalty and catalogue platform  
🚁 Commercial drone operator exploring AI powered inspection  
📍 Welwyn Garden City, UK

---

## 🛠️ Tech Stack

**AI and LLMs:** Ollama (local LLMs) · RAG with local embeddings · LLM tool calling and agents · Claude API (streaming) · Whisper speech to text · LLM benchmarking and evaluation (Hit@k, MRR)  
**Computer Vision and Robotics:** Python · OpenCV · YOLOv8 · PyTorch (CUDA)  
**Backend:** Node.js · Express · REST APIs · authentication and role based access  
**Frontend:** JavaScript (ES6+) · HTML · CSS · React · Progressive Web Apps  
**Databases:** MongoDB Atlas · Firebase  
**Integrations:** Stripe · Cloudinary  
**Deployment and Tools:** Render · Git · Linux

---

## 🚀 Projects

### 🧠 Local AI Lab: Offline LLM Assistant with RAG, Agents and Benchmarks
Private AI assistant that runs open source LLMs fully offline on an 8 GB laptop GPU through Ollama. Answers questions over PDFs with page level citations, understands photos, takes voice input with in-browser Whisper and runs an agent mode with tool calling. Includes three measurement harnesses: GPU speed (tokens/sec, time to first token, VRAM), retrieval quality (Hit@1, Hit@4, MRR) and a 25 task agent tool use benchmark.  
`Ollama` `RAG` `nomic-embed-text` `Tool calling` `Whisper` `JavaScript`  
🔗 [Repo](https://github.com/DPxFALCON/Local-LLM-RAG-Benchmark)

### 🏪 Phone & Vape Galaxy Platform
Full stack retail web app used by real customers: customer accounts, digital loyalty stamps, tiered loyalty levels, a live leaderboard, a product catalogue and a role based admin panel. Authentication written from scratch with scrypt password hashing, HMAC signed session cookies and rate limiting. Migrated from JSONBin to MongoDB Atlas.  
`Node.js` `Express` `MongoDB Atlas` `Stripe` `Cloudinary` `Render`  
🔗 [Live site](https://phoneandvapegalaxy.com) · source code available on request

### 🚁 HAWKEYE: Autonomous Drone Inspection System (MSc Dissertation)
Simulated inspection drone that plans its own coverage flight, detects cracks in concrete with YOLO or a classical vision baseline, georeferences and fuses each defect in metres, and writes an HTML inspection report. Measured how altitude and overlap trade detection quality against flight time: YOLO held F1 0.94 at 10 m in a 100 s mission, against 0.89 and 261 s for the best classical setup.  
`Python` `YOLOv8` `OpenCV` `PyTorch (CUDA)` `pytest`  
🔗 Demo and code available on request

### 🔍 RECON PRO: AI Web Vulnerability Scanner
Crawls a site, checks headers and subdomains against OWASP principles, and uses the Claude API with streaming to write readable security reports.  
`JavaScript` `Claude API`  
🔗 Code available on request

### 🏠 Drone AI Roof Inspection
Computer vision notebook for spotting cracks and damage in drone roof imagery.  
`Python` `OpenCV` · [Repo](https://github.com/DPxFALCON/Drone-AI-Roof-Inspection)

---

## 📬 Connect with Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Devprashad%20Pillai-blue?style=flat&logo=linkedin)](https://linkedin.com/in/devprashad-pillai)
[![Portfolio](https://img.shields.io/badge/Portfolio-dpxfalcon.github.io-black?style=flat)](https://dpxfalcon.github.io)
[![Email](https://img.shields.io/badge/Email-Devprashadpillai%40gmail.com-red?style=flat&logo=gmail)](mailto:Devprashadpillai@gmail.com)

*Open to AI engineering, backend and full stack roles in the UK* 🇬🇧
