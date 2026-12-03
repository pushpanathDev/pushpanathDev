<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,100:7c3aed&height=160&section=header&text=Pushpanath%20M%20R&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Software%20Engineer%20%C2%B7%20Applied%20AI&descSize=18&descAlignY=62" width="100%" alt="Pushpanath M R" />

<p align="center">
  <a href="https://pushpanath.dev"><img src="https://img.shields.io/badge/pushpanath.dev-7c3aed?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZD0iTTggNiAyIDEybDYgNk0xNiA2bDYgNi02IDZNMTQgMy41IDEwIDIwLjUiIGZpbGw9Im5vbmUiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSIyLjQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjwvc3ZnPg%3D%3D" alt="Portfolio" /></a>&nbsp;
  <a href="https://linkedin.com/in/pushpanathmr"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPGNpcmNsZSBjeD0iNC45IiBjeT0iNC45IiByPSIyLjMiIGZpbGw9IiNmZmYiLz48cmVjdCB4PSIyLjgiIHk9IjguOCIgd2lkdGg9IjQuMiIgaGVpZ2h0PSIxMi40IiBmaWxsPSIjZmZmIi8%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTkuNiA4LjhoNHYxLjhjLjYtMS4xIDItMi4xIDQtMi4xIDMuOCAwIDQuNiAyLjUgNC42IDUuOHY2LjloLTQuMnYtNi4xYzAtMS41IDAtMy4zLTItMy4zcy0yLjMgMS42LTIuMyAzLjJ2Ni4ySDkuNnoiLz48L3N2Zz4%3D" alt="LinkedIn" /></a>&nbsp;
  <a href="mailto:pushpanathmr@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>&nbsp;
  <a href="https://medium.com/@pushpanathmr"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPGVsbGlwc2UgY3g9IjYuNiIgY3k9IjEyIiByeD0iNi4zIiByeT0iNi40IiBmaWxsPSIjZmZmIi8%2BPGVsbGlwc2UgY3g9IjE2LjYiIGN5PSIxMiIgcng9IjMuMiIgcnk9IjYiIGZpbGw9IiNmZmYiLz48ZWxsaXBzZSBjeD0iMjEuOSIgY3k9IjEyIiByeD0iMS4xIiByeT0iNS40IiBmaWxsPSIjZmZmIi8%2BPC9zdmc%2B" alt="Medium" /></a>
</p>

## 🧠 About Me

```python
class Pushpanath:
    def __init__(self):
        self.role       = "Software Engineer · Applied AI"
        self.education  = "MTech Integrated Software Engineering @ VIT Chennai (2026)"
        self.experience = ["Software Development Intern, 5G L1 @ Nokia",
                           "Full-Stack Developer Intern @ CodeStreams"]
        self.builds     = ["Full-stack web & mobile apps", "ML models", "RAG systems"]
        self.status     = "Open to full-time Software / AI Engineering roles"

    def say_hi(self):
        print("Building tech that actually matters. Let's ship something cool.")
```

---

## 💼 Experience

### 🏢 Nokia Solutions & Networks
**Software Development Intern · 5G L1 (Physical Layer)** &nbsp;|&nbsp; `Aug 2025 – Jun 2026` &nbsp;|&nbsp; Bengaluru

- Built a near-complete **LLM prototype** (Claude with custom skills) that pulls pending **merge conflicts** between two diverging codebases and finds the related commits, speeding up human-reviewed fixes
- Extended **C++ PUCCH handling** in a 5G UE simulator to split incoming resources into **balanced batches**, so no single batch overloads the hardware
- Removed redundant MATLAB test vectors, **cutting binary size by ~40%**, and shipped changes through **Gerrit review and Jenkins CI**

### 🏫 CodeStreams Innovations
**Full-Stack Developer Intern** &nbsp;|&nbsp; `Aug 2023 – Oct 2023` &nbsp;|&nbsp; Bengaluru

Built a **school management system** used to run day-to-day school operations, covering both web and mobile:

- **Admin portal** in **React and Next.js** for school staff to manage the system from one place
- **Express backend** with **Firebase** for data storage
- **Companion mobile app** in **React Native**, so the same system works on phones

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🧩 [DevMind](https://github.com/pushpanathDev/DevMind)
**Ask a codebase anything, and get answers with file and line citations.**

- Code split with **tree-sitter for 14 languages**; embedding + BM25 search, reranked by a **cross-encoder**
- Correct file in the top 6 for **13 of 15** hand-labelled questions
- **LangGraph agent** with 5 tools, including a call-graph tracer over **31,640 edges**

`RAG` `LangGraph` `ChromaDB` `FastAPI`

</td>
<td width="50%" valign="top">

### 🚧 [Road Hazard Detection](https://github.com/pushpanathDev/road-hazard-detection)
**Real-time pothole & vehicle alerts for visually impaired pedestrians.**

- **YOLO26n** detector running at **~46 FPS** on video, with a 3-of-5-frame alert rule
- Traced weak results to **noisy labels**, switched datasets: pothole mAP50-95 **0.142 → 0.230**
- Leakage-free splits grouped by location

`PyTorch` `YOLO26` `OpenCV`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 👁️ [Retinal Disease Classification](https://github.com/pushpanathDev/Retinal-disease-classification)
**Detects 4 eye conditions from fundus images.**

- **92.9% test accuracy** with EfficientNet-B0 on patient-level splits
- **Grad-CAM** revealed the model taking a shortcut from camera markers, so I reported it instead of hiding it

`PyTorch` `EfficientNet` `Grad-CAM`

</td>
<td width="50%" valign="top">

### 💪 [Iron Arc](https://github.com/pushpanathDev/Iron_Arc-app)
**An Android strength-training app built for speed at the gym.**

- Fast workout logging, **AI-generated training plans**, analytics and **monthly reports**
- Full stack: mobile app, REST API, auth and database

`React Native` `Express` `PostgreSQL` `Firebase Auth`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 [Query Sheet](https://github.com/pushpanathDev/QuerySheet)
**Talk to your spreadsheets: no formulas, no filters.**

- Ask questions about business spreadsheet data in **plain English**
- An LLM reads the data and answers with **clear, AI-generated insights**
- Built for people who need answers from their data but don't write formulas

`LLM` `JavaScript`

</td>
<td width="50%" valign="top">

### 🏘️ Village Issue Reporting System
**Up next: rebuilding my IEEE paper's system end to end.**

- Villagers report local issues; AI routes them to the right department
- Planned as a fully deployed app

`Coming soon`

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,ts,js,pytorch,opencv,sklearn&perline=7" width="520" alt="Languages and ML" /><br/><br/>
  <img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,express,fastapi,postgres,supabase,firebase&perline=8" width="590" alt="Web" /><br/><br/>
  <img src="https://skillicons.dev/icons?i=docker,gcp,git,linux&perline=4" width="300" alt="Infra" />
</p>

<h4 align="center">Also: Ultralytics YOLO · Hugging Face Transformers · LangGraph · ChromaDB · MATLAB</h4>

---

## 🏆 Research & Recognition

- **IEEE, ICIITCEE 2026:** *AI-Driven Query Management and Issue Resolution System for Smart Villages* · [IEEE Xplore](https://ieeexplore.ieee.org/document/11394120)
- **Patent published (2025):** co-inventor of a smart IoT backpack with GPS tracking, SOS and route alerts, and environmental sensing · App. No. 202541046919 · [View publication](https://drive.google.com/file/d/1dT0kzVcGW3TyhzOrhimKoDgwo0O_oItx/view?usp=sharing)
- **Google Cloud Arcade:** all 4 seasons completed at the top tier, with 70+ skill badges

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,100:1e1b4b&height=90&section=footer" width="100%" alt="" />