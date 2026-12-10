<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0d1117,50:24382b,100:a3ff6f&text=Mohammad%20Yusha&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=Applied%20AI%20Engineer%20%C2%B7%20Full-Stack%20Developer%20%C2%B7%20Builder&descColor=e6edf3&descSize=16&descAlignY=60" width="100%" />

<a href="https://github.com/md-Yusha/md-Yusha">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=A3FF6F&center=true&vCenter=true&width=640&lines=I+build+systems%2C+not+just+software.;Intelligent+developer+tools+%26+AI+infrastructure.;Full-stack+products+that+solve+real+problems." alt="Typing intro" />
</a>

<br/>

<a href="https://yusha.me"><img src="https://img.shields.io/badge/PORTFOLIO-yusha.me-a3ff6f?style=for-the-badge&logo=googlechrome&logoColor=111111&labelColor=111111" /></a>
<a href="https://linkedin.com/in/md-yusha0001"><img src="https://img.shields.io/badge/LINKEDIN-Connect-8b9cff?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=111111" /></a>
<a href="https://github.com/md-Yusha"><img src="https://img.shields.io/badge/GITHUB-md--Yusha-ffb86b?style=for-the-badge&logo=github&logoColor=white&labelColor=111111" /></a>

<br/><br/>

<img src="https://img.shields.io/badge/APPLIED_AI-ENGINEERING-a3ff6f?style=flat-square&labelColor=111111" />
<img src="https://img.shields.io/badge/FULL_STACK-DEVELOPMENT-8b9cff?style=flat-square&labelColor=111111" />
<img src="https://img.shields.io/badge/BUILDING-BUILDEX-ffb86b?style=flat-square&labelColor=111111" />

</div>

<br/>

## 👋 About

Applied AI Engineer focused on **intelligent developer tools**, **AI infrastructure**, and **full-stack product engineering**.

I enjoy working where AI meets real-world engineering: designing systems, understanding architectures, and building products that solve actual problems.

Currently building **[Buildex](#-featured-project--buildex)**, an AI-powered development environment designed to make developers *understand* what they build.

> 🌐 **Portfolio:** [yusha.me](https://yusha.me) &nbsp;·&nbsp; 💼 **LinkedIn:** [md-yusha0001](https://linkedin.com/in/md-yusha0001)

<br/>

---

## 🚀 Featured Project — Buildex

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=170&color=0d1117&text=BUILDEX&fontColor=a3ff6f&fontSize=64&fontAlignY=43&desc=AI%20THAT%20HELPS%20YOU%20BUILD%2C%20NOT%20COPY.&descColor=ffffff&descSize=13&descAlignY=68" width="100%" />

### An AI-native development environment

**Not another code generator. A development environment built around understanding.**

<img src="https://img.shields.io/badge/🏆_First_Prize-Computer_Science_Stream-a3ff6f?style=for-the-badge&labelColor=111111" />
<img src="https://img.shields.io/badge/MVJ_Project_Expo-2026-ffb86b?style=for-the-badge&labelColor=111111" />

</div>

<br/>

Buildex started with a simple observation:

> AI has made generating code incredibly easy, but generating code and understanding software are two very different things.

Most AI coding tools focus on producing the final output. Buildex takes a different approach: helping developers understand the problem, the code, the reasoning, and the process behind building software. The goal is to turn AI from a code generator into an actual **development mentor**.

<details>
<summary><b>💡 The philosophy behind Buildex</b></summary>

<br/>

- Don't blindly generate entire applications.
- Help developers understand what they are writing.
- Explain concepts in the context of their actual project.
- Make debugging an opportunity to learn.
- Guide users through development rather than replacing their thinking.

Buildex is designed particularly around students and developers who want to become independent problem solvers.

</details>

### ⚙️ What we've engineered

| | Capability | What it does |
|:--:|---|---|
| 🧠 | **Context-aware AI development** | IDE-aware conversations with assistance based on project files, code explanations, and guided implementation that considers your current code. |
| 🔎 | **Advanced RAG-based indexing** <br/><sub>🆕 Recently implemented</sub> | Indexes project information and retrieves relevant context, so the agent understands what the student is building before telling them how to build it. |
| 💬 | **Interactive doubt-solving** | Select any portion of code and ask questions without leaving the workflow, with explanations tied to the surrounding context. |
| 🐞 | **Contextual debugging** | Uses file and line references to identify problematic code, explain *why* it fails, and teach how to approach the fix. |
| 🧭 | **Code-state awareness** | Maintains relevant development context throughout the workflow instead of treating every prompt in isolation. |
| 🪜 | **Guided development workflow** | Breaks development into understandable steps: requirement, exploration, concepts, incremental building, and a result you actually understand. |

<br/>

### 🏗️ Under the hood

Buildex is not just an AI chat interface placed inside an editor. It brings together the IDE, AI integration, contextual indexing, backend infrastructure, and deployment automation.

```mermaid
flowchart TD
    A["👤 Developer"] --> B["Buildex IDE"]
    B --> C["AI Interaction Layer"]
    B --> D["Project Context"]
    D --> E["Advanced RAG Indexing"]
    E --> F["Context Retrieval"]
    C --> G["🤖 AI Agent"]
    F --> G
    G --> H["Contextual Guidance"]
    G --> I["Code Explanation"]
    G --> J["Debugging Assistance"]
    H --> B
    I --> B
    J --> B

    style A fill:#202b24,stroke:#a3ff6f,color:#fff
    style B fill:#1c2333,stroke:#8b9cff,color:#fff
    style C fill:#1c2333,stroke:#8b9cff,color:#fff
    style D fill:#1c2333,stroke:#8b9cff,color:#fff
    style E fill:#24382b,stroke:#a3ff6f,color:#fff
    style F fill:#24382b,stroke:#a3ff6f,color:#fff
    style G fill:#24382b,stroke:#a3ff6f,stroke-width:3px,color:#fff
    style H fill:#3a2e1c,stroke:#ffb86b,color:#fff
    style I fill:#3a2e1c,stroke:#ffb86b,color:#fff
    style J fill:#3a2e1c,stroke:#ffb86b,color:#fff
```

#### ☁️ CI/CD & AWS infrastructure

An automated CI/CD pipeline moves Buildex beyond a locally running prototype toward a product with proper deployment and release infrastructure.

- **AWS Lambda**-powered automation
- Integrated AWS service infrastructure
- Automated CI/CD workflows
- Deployment and release pipeline engineering

#### 🧰 Technology stack

| Layer | Technologies |
|---|---|
| 🖥️ **IDE foundation** | ![VS Code OSS](https://img.shields.io/badge/VS_Code_OSS-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) |
| 🎨 **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| 🤖 **AI integration** | ![LLM APIs](https://img.shields.io/badge/LLM_APIs-a3ff6f?style=flat-square&labelColor=111111) ![Pollinations](https://img.shields.io/badge/Pollinations_API-8b9cff?style=flat-square&labelColor=111111) |
| 🔎 **Context engineering** | ![RAG](https://img.shields.io/badge/Advanced_RAG-a3ff6f?style=flat-square&labelColor=111111) ![Indexing](https://img.shields.io/badge/Indexing_%26_Retrieval-ffb86b?style=flat-square&labelColor=111111) |
| ☁️ **Cloud & automation** | ![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) |
| ⚡ **Systems engineering** | ![Rust](https://img.shields.io/badge/Rust-ongoing_migration-CE422B?style=flat-square&logo=rust&logoColor=white) |

### 🛣️ What's next

<div align="center">

`Advanced RAG` &nbsp;✅ → &nbsp;`Rust Migration` &nbsp;🔨 → &nbsp;`Open Beta` &nbsp;🧪 → &nbsp;`Public Release` &nbsp;🚀

</div>

- **Complete migration to Rust** — a major engineering transition toward a more efficient, cohesive, and production-ready foundation.
- **Open Beta** — putting Buildex in the hands of developers and students, collecting feedback, and iterating toward a stable release.

<div align="center">

**Buildex — AI That Helps You Build, Not Copy.**

</div>

<br/>

---

## 🧪 Other Engineering Work

<table>
<tr>
<td width="50%" valign="top">

### 🤖 Applied AI & Intelligent Systems
Exploring practical applications of ML, retrieval systems, LLMs, and agentic workflows.

- RAG pipelines and document intelligence
- LLM-powered applications
- AI agents and multi-agent architectures
- Computer vision and machine learning

</td>
<td width="50%" valign="top">

### 📱 Full-Stack & Mobile Engineering
Building complete products, from frontend experiences to backend infrastructure.

- React, Next.js and Vite
- Django, FastAPI and Express
- React Native and Expo
- PostgreSQL, MongoDB and Firebase
- Linux, Nginx, Gunicorn and cloud deployment

</td>
</tr>
</table>

<br/>

---

## 🛠️ Technical Toolkit

<div align="center">

<img src="https://skillicons.dev/icons?i=py,c,cpp,java,js,ts,go,rust&theme=dark" /><br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind,django,fastapi,express&theme=dark" /><br/>
<img src="https://skillicons.dev/icons?i=postgres,mongodb,sqlite,firebase,aws,azure,linux,nginx&theme=dark" /><br/>
<img src="https://skillicons.dev/icons?i=git,github,figma,vscode,numpy,pandas,sklearn&theme=dark" />

</div>

<br/>

| Domain | Stack |
|---|---|
| 💻 **Languages** | Python · C · C++ · Java · JavaScript · TypeScript · Go · SQL |
| 📊 **AI / ML** | Scikit-learn · NumPy · Pandas · Computer Vision |
| 🧠 **LLM Engineering** | RAG · LangChain · LangGraph · LLM APIs |
| 🎨 **Frontend** | React · Next.js · Vite · Tailwind CSS |
| ⚙️ **Backend** | Django · FastAPI · Express.js |
| 📱 **Mobile** | React Native · Expo |
| 🗄️ **Databases** | PostgreSQL · MongoDB · SQLite · Firebase |
| ☁️ **Cloud / DevOps** | AWS · Azure · Linux · Nginx · Gunicorn |
| 🧰 **Tools** | Git · GitHub · Figma · VS Code |

<br/>

---

## 🤝 Leadership & Community

### President — Tensor Club, MVJCE

Leading a student technical community focused on practical AI/ML learning and collaborative engineering.

- 🛠️ Organizing technical workshops and hands-on sessions
- 📚 Encouraging project-based learning
- 🤖 Exploring agentic AI, multi-agent systems, and machine learning
- 🌱 Helping students move from theoretical knowledge to working implementations

<br/>

---

## 🔭 Currently Building

| | Focus | Areas |
|:--:|---|---|
| 🟢 | **Buildex** | Advanced RAG · Rust migration · Open Beta |
| 🟣 | **AI Engineering** | Retrieval systems · Agentic workflows · LLM applications |
| 🟠 | **Product Engineering** | Full-stack applications · Mobile · Cloud infrastructure |
| 🔵 | **Developer Experience** | Intelligent tools · Code understanding · Guided learning |

<br/>

---

## 📈 GitHub Snapshot

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=md-Yusha&show_icons=true&theme=transparent&title_color=a3ff6f&icon_color=8b9cff&text_color=8b949e&hide_border=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=md-Yusha&layout=compact&theme=transparent&title_color=a3ff6f&text_color=8b949e&hide_border=true" />

</div>

<br/>

<div align="center">

### Let's build something meaningful.

<a href="https://yusha.me"><img src="https://img.shields.io/badge/Visit_my_portfolio-yusha.me-a3ff6f?style=for-the-badge&labelColor=111111" /></a>

<sub>Understand deeply. Engineer thoughtfully. Build continuously.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:a3ff6f,50:24382b,100:0d1117&section=footer" width="100%" />

</div>
