<!-- ============ HEADER ============ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,18,24&height=230&section=header&text=Wasif%20Ali%20Kazmi&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Telephony%20%E2%80%A2%20AI%20Voice%20Agents%20%E2%80%A2%20Full-Stack%20Engineering&descSize=18&descAlignY=58" width="100%" alt="header"/>

<a href="https://github.com/wasif92642">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3200&pause=900&color=22D3EE&center=true&vCenter=true&width=720&lines=Hi+%F0%9F%91%8B+I'm+Wasif+%E2%80%94+Asterisk+%2B+AI+Voice+Engineer;Building+multilingual+voice+%26+WhatsApp+AI+platforms;Real-time+translation+for+Urdu%2C+Sindhi%2C+Punjabi+%26+Pashto;Node.js+%7C+Python+%7C+Docker+%7C+WebRTC+%7C+SIP" alt="Typing SVG" />
</a>

<br/>

<img src="https://komarev.com/ghpvc/?username=wasif92642&label=Profile%20views&color=0e75b6&style=for-the-badge" alt="views"/>
<img src="https://img.shields.io/github/followers/wasif92642?style=for-the-badge&logo=github&color=8b5cf6" alt="followers"/>
<img src="https://img.shields.io/badge/Open%20to-Collaboration-22c55e?style=for-the-badge&logo=handshake&logoColor=white" alt="open"/>

</div>

---

## 👨‍💻 About Me

```js
const wasif = {
  name:      "Wasif Ali Kazmi",
  handle:    "@wasif92642",
  role:      "Telephony & AI Voice Platform Engineer / Full-Stack Developer",
  focus:     ["Asterisk / FreePBX", "AI voice agents", "WebRTC", "WhatsApp Business API"],
  languages: ["Urdu", "Sindhi", "Punjabi", "Pashto", "English"],   // the callers I build for
  currently: "Shipping EngagexCRM — a multilingual voice + WhatsApp AI platform",
  funFact:   "I debug DTLS fingerprints for fun (and sometimes out of necessity) 📞",
};
```

- 🔭 Building **Engagex Nova** — a multilingual **voice + WhatsApp AI** platform
- 📞 Engineering **call-center automation** on Asterisk 20 LTS with ARI, AMI, PJSIP & AudioSocket
- 🌍 Tuning AI agents for **Urdu, Sindhi, Punjabi & Pashto** callers (VAD thresholds, prompts, real-time translation)
- 🐳 Self-hosting everything with **Docker Compose + Coolify** on Ubuntu VPS
- 💬 Ask me about SIP trunks, WebRTC, RAG voice agents, or Meta Cloud API testing

---

## 💼 Experience & Projects

<table>
<tr>
<td width="50%" valign="top">

### 🤖 EngagexCRM / Engagex Nova
**AI Voice & WhatsApp Platform**

- Multilingual AI voice-agent platform with **RAG-powered** answers
- Asterisk 20 ↔ **ARI / PJSIP / AudioSocket** ↔ AI engine
- Dockerized 5-service stack (Postgres → backend → frontend + AI engine → local AI) with healthcheck-based `depends_on`
- Local LLM / embeddings via **Ollama** (`bge-m3`)
- Deploy automation, rollback and orphan-process cleanup scripts

`Asterisk` `Docker` `PostgreSQL` `RAG` `Ollama` `Coolify`

</td>
<td width="50%" valign="top">

### ☎️ Call-Center Platform
**Node.js + Asterisk**

- Real-time agent/supervisor platform using **ARI, AMI, Socket.IO, MySQL**
- Mixed **UDP AI-agent + WebRTC browser** PJSIP endpoints
- Debugged WebRTC **DTLS fingerprints**, Stasis app crashes & DID-stripping dialplan issues
- Evaluated **real-time translation** pipelines (GPT-Realtime-Translate vs ElevenLabs + NLLB-200)
- Call-recording retrieval & config management via ARI/AMI

`Node.js` `WebRTC` `PJSIP` `Socket.IO` `MySQL`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎙️ AVA Voice-Agent Automation
**Asterisk / FreePBX integration**

- AVA-based call-center automation integrated with FreePBX
- Tuned **VAD thresholds** for multilingual callers
- Prompt-engineered **complaint-registration tool** flows
- SIP trunk IP-auth, `local_net` / multi-NIC NAT fixes, queue strategy tuning

`AVA` `FreePBX` `SIP` `Prompt Engineering`

</td>
<td width="50%" valign="top">

### 💬 WhatsApp Campaign Platform
**Meta WhatsApp Business Cloud API**

- Campaign platform on Cloud API **v20.0**
- Built a full **Flask + SQLite mock of Meta's API**: send endpoint, webhook handshake, status callbacks (`sent → delivered → read / failed`), real error codes & rate limits
- Live dashboard with **load-test trigger** and inbound-message simulator

`Python` `Flask` `SQLite` `Webhooks` `Load Testing`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🛠️ Infrastructure & DevOps
Self-hosted **Ubuntu VPS** fleet · **Coolify** deployments · Let's Encrypt SSL · `systemd-resolved` / Netplan DNS fixes · Docker storage audits · `tcpdump`, `journalctl`, UFW / iptables troubleshooting

</td>
</tr>
</table>

---

## 🧰 Tech Stack

<div align="center">

**Telephony & Voice**

![Asterisk](https://img.shields.io/badge/Asterisk_20_LTS-F68D2E?style=for-the-badge&logo=asterisk&logoColor=white)
![FreePBX](https://img.shields.io/badge/FreePBX-1E88E5?style=for-the-badge)
![SIP](https://img.shields.io/badge/SIP%20%2F%20PJSIP-0F172A?style=for-the-badge)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white)
![ARI](https://img.shields.io/badge/ARI%20%2F%20AMI-8B5CF6?style=for-the-badge)
![JsSIP](https://img.shields.io/badge/JsSIP-0EA5E9?style=for-the-badge)

**Languages & Frameworks**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**AI & Data**

![OpenAI](https://img.shields.io/badge/OpenAI%20Realtime-412991?style=for-the-badge&logo=openai&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-111111?style=for-the-badge&logo=ollama&logoColor=white)
![RAG](https://img.shields.io/badge/RAG%20%2F%20bge--m3-F43F5E?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

**DevOps & Cloud**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Coolify](https://img.shields.io/badge/Coolify-6B16ED?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

**APIs**

![WhatsApp](https://img.shields.io/badge/WhatsApp%20Business%20Cloud%20API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![Meta](https://img.shields.io/badge/Meta%20Graph%20API-0467DF?style=for-the-badge&logo=meta&logoColor=white)

</div>

---

## 🏗️ How My Voice Stack Fits Together

```mermaid
flowchart LR
    A[📞 SIP Trunk / PSTN] --> B[Asterisk 20 LTS<br/>PJSIP · ARI · AudioSocket]
    W[🌐 WebRTC / JsSIP Agents] --> B
    B --> C{AI Engine<br/>AVA + RAG}
    C --> D[🧠 LLM / Realtime Translate]
    C --> E[(PostgreSQL · MySQL)]
    B --> F[Node.js Backend<br/>Socket.IO]
    F --> G[🖥️ Engagex Dashboard]
    H[💬 WhatsApp Cloud API] --> F
    style B fill:#0ea5e9,color:#fff
    style C fill:#8b5cf6,color:#fff
    style F fill:#22c55e,color:#fff
```

---

## 📊 GitHub Stats

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=wasif92642&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&count_private=true" alt="stats"/>
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=wasif92642&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="languages"/>

<img src="https://streak-stats.demolab.com?user=wasif92642&theme=tokyonight&hide_border=true&background=0d1117" alt="streak"/>

<img src="https://github-profile-trophy.vercel.app/?username=wasif92642&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=7" alt="trophies"/>

</div>

### 🐍 Contribution Snake

<div align="center">
  <img src="https://raw.githubusercontent.com/wasif92642/wasif92642/output/github-contribution-grid-snake-dark.svg" alt="snake animation"/>
</div>

---

## 🤝 Let's Connect

<div align="center">

<!-- Replace the placeholder links below with your real ones -->
[![GitHub](https://img.shields.io/badge/GitHub-wasif92642-181717?style=for-the-badge&logo=github)](https://github.com/wasif92642)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-LINKEDIN/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL@example.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Chat-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/YOUR-NUMBER)

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&duration=4000&pause=1200&color=A78BFA&center=true&vCenter=true&width=600&lines=%22Make+every+call+count.%22;Open+to+telephony+%26+AI+voice+projects+%F0%9F%9A%80" alt="footer typing"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,18,24&height=110&section=footer" width="100%" alt="footer"/>

</div>
