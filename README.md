<div align="center">

# Hakan İslam Özdoğan

**Full-Stack Developer · Computer Vision · Computer Engineering @ ISUBÜ ('27)**

I build practical systems that make decisions clearer and reduce workload,
from production web platforms for real clients to YOLO models that spot aircraft from a phone camera.

[![Portfolio](https://img.shields.io/badge/Portfolio-hakaniozdogan.github.io-0A66C2?style=flat-square&logo=googlechrome&logoColor=white)](https://hakaniozdogan.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hakan%20%C4%B0slam%20%C3%96zdo%C4%9Fan-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hakan-islam-%C3%B6zdo%C4%9Fan-35510a2a6/)
![Location](https://img.shields.io/badge/Isparta%2C%20T%C3%BCrkiye-open%20to%20relocation-555?style=flat-square&logo=googlemaps&logoColor=white)

</div>

---

### At a glance

- 🚀 **Shipped 2 production platforms for paying clients** as a freelancer: a national medical congress system and a map-based real-estate marketplace.
- 🎯 **Built Gözcü**, an aircraft / helicopter / UAV / missile detector. v2 reached **mAP50 0.913** on validation (v1: 0.775) on top of an 88,000+ image data pipeline I designed.
- 🛡️ **Go internship at Arjeta**: network tooling with SMTP, WHOIS and DNS implemented from scratch, live intrusion detection, and a 64-class multilingual domain classifier.
- ✈️ **TEKNOFEST 2026 · Çelikkubbe** air-defense software team: simulation and performance logging for a YOLOv8 + OpenCV pipeline.
- 🧪 I like measuring things: e.g. benchmarking 6 LLMs across 2,400 judged answers for **$0.59** total.

---

### ⭐ Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### [Gözcü: Aerial Target Detection](https://github.com/HakaniOzdogan/Gozcu)
<a href="https://github.com/HakaniOzdogan/Gozcu"><img src="https://raw.githubusercontent.com/HakaniOzdogan/Gozcu/main/docs/gorseller/egitim_egrileri_v1_v2.png" alt="Gözcü v1 vs v2 training curves"></a>

Real-time detection of aircraft, helicopters, UAVs and missiles from a phone camera. The repo documents the whole journey: data collection, near-duplicate removal, auto-labeling, visual audits, and why each decision was made.

**v1 → v2:** recall 0.685 → **0.857**, mAP50 0.775 → **0.913**

`YOLO11` `PyTorch` `Grounding DINO` `OpenCV` `Colab L4`

</td>
<td width="50%" valign="top">

#### [AI Video Editor](https://github.com/HakaniOzdogan/AI-Video-Editor)
<a href="https://github.com/HakaniOzdogan/AI-Video-Editor"><img src="https://raw.githubusercontent.com/HakaniOzdogan/AI-Video-Editor/main/docs/images/03-editor.png" alt="AI Video Editor"></a>

Turns raw clips, photos and music into beat-synced 4K promo videos. Scenes are scored and picked with Claude Vision, every render is graded A–F by a 3-layer QC, and you refine it by chatting ("cut faster").

`Electron` `Python` `FFmpeg` `Claude API` `Remotion`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [AI Interview Coach](https://github.com/HakaniOzdogan/AI-Interview-Coach)
<a href="https://github.com/HakaniOzdogan/AI-Interview-Coach"><img src="https://raw.githubusercontent.com/HakaniOzdogan/AI-Interview-Coach/main/docs/images/03-rapor-ozet.png" alt="AI Interview Coach report"></a>

Mock interviews on camera with real-time eye-contact, posture and speech analysis, plus evidence-based feedback from a **fully local** LLM. No interview data leaves the machine.

`React` `.NET 8` `faster-whisper` `Ollama` `MediaPipe`

</td>
<td width="50%" valign="top">

#### [AI Recruitment Platform](https://github.com/HakaniOzdogan/AI-Recruitment-Platform)
<a href="https://github.com/HakaniOzdogan/AI-Recruitment-Platform"><img src="https://raw.githubusercontent.com/HakaniOzdogan/AI-Recruitment-Platform/main/docs/images/02-ilan-eslesme.png" alt="AI Recruitment Platform matching"></a>

End-to-end ATS: automatic CV parsing, 0–100 candidate–job matching with reasons, AI-assisted interviews and structured scorecards. The final say always stays with a human. Role-based access and a KVKK audit trail.

`.NET 8` `React` `PostgreSQL`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Subnet Workbench](https://github.com/HakaniOzdogan/Go_Ip_Planner)
<a href="https://github.com/HakaniOzdogan/Go_Ip_Planner"><img src="https://raw.githubusercontent.com/HakaniOzdogan/Go_Ip_Planner/main/docs/screenshots/ids-monitor-tab.png" alt="Subnet Workbench IDS monitor"></a>

Subnet calculator, port scanner, packet capture and live IDS in one UI. Core rule: **no protocol libraries**. SMTP, WHOIS, DNS and port scanning are written by hand on `net`/`bufio`.

`Go` `Vue 3` `gopacket`

</td>
<td width="50%" valign="top">

#### [LLM-as-a-Judge Benchmark](https://github.com/HakaniOzdogan/LLM-Judge-Odev)
**[📊 Interactive report card →](https://hakaniozdogan.github.io/LLM-Judge-Odev/rapor/model_karnesi.html)**

6 models (Qwen and Mistral, cheap / mid / premium) × 100 Turkish questions × 4 temperature/top_p settings, scored by an out-of-family judge.

**Findings:** price tier matters 4× more than model family (13.1 vs 3.2 pts). Temperature barely moved accuracy but rewrote 10–38% of the answers. The recommended model is as accurate as the top tier at 1.5–6× lower cost.

`Python` `OpenRouter` `pandas` `statistics`

</td>
</tr>
</table>

---

### 💼 Experience

| Role | What I delivered |
|---|---|
| **KongreHub**: Full-Stack Developer · *Freelance, team of 4* · Sep 2026 – now | Registration, accommodation, abstract review and payments for a national medical congress. Authored **60% of frontend / 44% of backend** commits. Next.js + Django REST, PostgreSQL, Redis/Celery, S3, GitHub Actions → Azure CI/CD. **[🌐 Live site](https://www.cocukhemsireligi2027.com/tr)** · *(private client code)* |
| **EmlakVitrin**: Full-Stack Developer · *Freelance, solo* · Aug – Sep 2026 | Real-estate marketplace with **PostGIS + Leaflet radius search**, 14-module NestJS API and 32-page React UI delivered in 6 weeks. Socket.io notifications, S3 presigned uploads. *(private client code)* |
| **Arjeta**: Software Engineering Intern (Go) · Jul 2026 | [Subnet Workbench](https://github.com/HakaniOzdogan/Go_Ip_Planner), [XLM-RoBERTa domain classifier](https://github.com/HakaniOzdogan/go-weborganizer-proje4) (64 categories, TR/EN), [DNS Checker](https://github.com/HakaniOzdogan/Go_Dns_Checker), [SQL Runner with audit log](https://github.com/HakaniOzdogan/Go_Sorgu_denetim). |
| **TEKNOFEST 2026 · Çelikkubbe**: Software Team · Mar – Apr 2026 | Simulation and performance-logging module for the YOLOv8 + OpenCV target detection pipeline. |

---

### 🔬 More projects & research

<details>
<summary><b>AI & machine learning</b></summary>
<br>

- **[Multilingual Domain Classifier](https://github.com/HakaniOzdogan/go-weborganizer-proje4)**: XLM-RoBERTa, 64 categories in Turkish and English, phishing detection, active learning and label cleaning.
- **[DavetiyeAI](https://github.com/HakaniOzdogan/Ai_Davetiye_Sistemi)**: Invitation text generation and order management for print shops. A fully local LLM (Ollama + Qwen 2.5) streams the text over SSE, orders go through customer approval, and PDFs are produced by a BullMQ worker. pnpm/Turborepo monorepo.
- **[Site Assistant](https://github.com/HakaniOzdogan/Site_Asistan)**: WhatsApp bot for apartment management. Claude classifies residents' messages (repair / dues / complaint) and managers track them in a web panel. FastAPI, Twilio, PostgreSQL.
- **[AI Photo Booth](https://github.com/HakaniOzdogan/Klup_ai_gorunum)**: Built for the Cyber Security & AI Society's booth week. Anime style transfer (AnimeGANv2 / ONNX) inside a branded frame, with a QR code to download the photo. Streamlit.

</details>

<details>
<summary><b>Algorithms & optimization</b></summary>
<br>

- **[Istanbul Tour Route (ACO)](https://github.com/HakaniOzdogan/Istanbul_Tur)**: Ant Colony Optimization on a real TSP over 15 sites in the Historic Peninsula, using Google Maps distance matrices with a Haversine fallback. Interactive Folium map and convergence plots in Streamlit.

</details>

<details>
<summary><b>Security, networking & systems</b></summary>
<br>

- **[Go IDS](https://github.com/HakaniOzdogan/IDS---Intrusion-Detection-System--)**: Network and host intrusion detection with signature and anomaly engines, correlation scoring, alerting, Prometheus metrics and a Vue dashboard.
- **[Apartment Management](https://github.com/HakaniOzdogan/Go_Apartman_Yonetim)**: Layered Go backend.
- **STM32 two-channel oscilloscope** *(in progress, coursework)*: Register-level firmware on STM32F4 (no HAL) with a Python GUI.

</details>

<details>
<summary><b>.NET & web</b></summary>
<br>

- **[FilmDiziTakip](https://github.com/HakaniOzdogan/FilmDiziTakip)**: .NET MAUI movie and series tracker with user and admin panels, ratings, watch history, REST API and SQL Server.
- **[AksesuarSatisSitesi](https://github.com/HakaniOzdogan/AksesuarSatisSitesi)**: ASP.NET Core MVC e-commerce site with admin panel, cart, coupons and Google OAuth login.
- **[Portfolio](https://github.com/HakaniOzdogan/hakaniozdogan.github.io)**: Next.js + Tailwind résumé site with role-tailored variants.

</details>

---

### 🧰 Tech stack

| | |
|---|---|
| **Languages** | ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Backend** | ![Django](https://img.shields.io/badge/Django%20REST-092E20?style=flat-square&logo=django&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![.NET](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Vue](https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **AI / CV** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO11-111F68?style=flat-square&logo=ultralytics&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![HuggingFace](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Claude](https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) |
| **Data & DevOps** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2B%20PostGIS-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) |

---

### 🌱 Right now

- Training and evaluating **Gözcü v2** on a held-out test set, then shipping it to Android.
- Finishing a **register-level STM32 oscilloscope** for my embedded systems course.
- Graduating **June 2027**, open to full-stack, backend and computer-vision roles.

<div align="center">
<br>
<sub>Most of my client work lives in private repos. Happy to walk through it in an interview.</sub>
</div>
