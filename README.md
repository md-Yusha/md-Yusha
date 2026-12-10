# Mohammad Yusha

<p align="left">
  <img src="https://img.shields.io/badge/APPLIED_AI-ENGINEERING-a3ff6f?style=flat-square&labelColor=111111" />
  <img src="https://img.shields.io/badge/FULL_STACK-DEVELOPMENT-111111?style=flat-square&color=8b9cff" />
  <img src="https://img.shields.io/badge/BUILDING-BUILDEX-111111?style=flat-square&color=ffb86b" />
</p>

### I build systems, not just software.

Applied AI Engineer focused on intelligent developer tools, AI infrastructure, and full-stack product engineering.

I enjoy working where AI meets real-world engineering — designing systems, understanding architectures, and building products that solve actual problems.

Currently building **Buildex**, an AI-powered development environment designed to make developers understand what they build.

[LinkedIn](https://linkedin.com/in/md-yusha0001) · [GitHub](https://github.com/md-Yusha) · [Portfolio](https://yusha.me)

---

# 01 — FEATURED PROJECT

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=180&color=0d1117&text=BUILDEX&fontColor=a3ff6f&fontSize=64&fontAlignY=43&desc=AI%20THAT%20HELPS%20YOU%20BUILD%2C%20NOT%20COPY.&descColor=ffffff&descSize=13&descAlignY=68" width="100%" />

### An AI-native development environment.

**Not another code generator. A development environment built around understanding.**

</div>

Buildex started with a simple observation:

AI has made generating code incredibly easy, but generating code and understanding software are two very different things.

Most AI coding tools focus on producing the final output. Buildex takes a different approach — helping developers understand the problem, the code, the reasoning, and the process behind building software.

The goal is to turn AI from a code generator into an actual development mentor.

<details>
<summary><b>01. The philosophy behind Buildex</b></summary>

- Don't blindly generate entire applications.
- Help developers understand what they are writing.
- Explain concepts in the context of their actual project.
- Make debugging an opportunity to learn.
- Guide users through development rather than replacing their thinking.

Buildex is designed particularly around students and developers who want to become independent problem solvers.

</details>

## What we've engineered

### 01 / Context-aware AI development

An AI assistant integrated into the development environment, designed to understand the developer's working context.

- IDE-aware conversations.
- Contextual assistance based on project files.
- Code explanations and guided implementation.
- Assistance that considers the developer's current code rather than treating every question independently.

### 02 / Advanced RAG-based indexing

<sub>RECENTLY IMPLEMENTED — A major step towards better contextual intelligence.</sub>

One of the most important recent additions to Buildex is an advanced Retrieval-Augmented Generation indexing system.

A general-purpose LLM doesn't automatically understand an entire software project. Without relevant context, its guidance can be generic, disconnected, or inaccurate.

We introduced advanced RAG-based indexing to provide the AI agent with more relevant project context.

The system is designed to:

- Index project information for contextual retrieval.
- Retrieve relevant information instead of relying entirely on the immediate conversation.
- Give the agent better visibility into the student's project.
- Ground explanations and guidance in the actual development context.
- Help the agent provide clearer, more relevant step-by-step assistance.

The objective is simple: **the agent should understand what the student is building before telling them how to build it.**

### 03 / Interactive doubt-solving

Developers can select specific portions of code and ask questions about them.

- Understand selected code.
- Break down unfamiliar logic.
- Ask questions without leaving the development workflow.
- Get explanations connected to the surrounding context.

### 04 / Contextual debugging

Debugging should explain the problem, not just provide a replacement.

Buildex incorporates contextual debugging workflows using information such as file and line references.

- Identify problematic code.
- Understand why something is failing.
- Receive explanations of potential issues.
- Learn how to approach the correction.

### 05 / Code-state awareness

The development experience is designed around the actual state of the user's code.

Rather than treating every interaction as an isolated prompt, Buildex aims to maintain relevant development context throughout the workflow.

### 06 / Guided development workflow

Instead of simply handing over a complete solution, Buildex breaks down development into understandable steps.

The focus is on:

- Understanding the requirement.
- Exploring the implementation.
- Learning the underlying concepts.
- Building incrementally.
- Understanding the final result.

---

## Under the hood

Buildex is not just an AI chat interface placed inside an editor. It involves the IDE, AI integration, contextual indexing, backend infrastructure, and deployment automation working together.

### Engineering architecture

```mermaid
flowchart TD
    A["Developer"] --> B["Buildex IDE"]
    B --> C["AI Interaction Layer"]
    B --> D["Project Context"]
    D --> E["Advanced RAG Indexing"]
    E --> F["Context Retrieval"]
    C --> G["AI Agent"]
    F --> G
    G --> H["Contextual Guidance"]
    G --> I["Code Explanation"]
    G --> J["Debugging Assistance"]
    H --> B
    I --> B
    J --> B

    style A fill:#202b24,stroke:#a3ff6f,color:#fff
    style G fill:#24382b,stroke:#a3ff6f,color:#fff
    style E fill:#24382b,stroke:#a3ff6f,color:#fff
```

### CI/CD & AWS infrastructure

We also engineered an automated CI/CD pipeline for Buildex.

The deployment workflow uses **AWS Lambda functions** to orchestrate automation, alongside integrated AWS services.

This moves Buildex beyond a locally running prototype towards a product with a proper deployment and release infrastructure.

Key engineering focus:

- AWS Lambda-powered automation.
- Integrated AWS service infrastructure.
- Automated CI/CD workflows.
- Deployment and release pipeline engineering.

---

## Technology stack

| Layer | Technologies |
|---|---|
| IDE foundation | VS Code OSS |
| Frontend | React |
| AI integration | LLM APIs, Pollinations API |
| Context engineering | Advanced RAG, indexing, retrieval |
| Cloud & automation | AWS Lambda, AWS services |
| Systems engineering | Rust *(ongoing migration)* |

The architecture and implementation are evolving as we move towards the next release.

---

## What's next?

<sub>IN DEVELOPMENT — THE NEXT PHASE OF BUILDEX</sub>

### A complete migration to Rust

We are currently working towards moving Buildex completely to Rust.

This is a major engineering transition, with the goal of building a more efficient, cohesive, and production-ready foundation.

### Open Beta

The next major milestone is taking Buildex beyond internal development and opening it up to developers and students.

The aim is to put the product in the hands of actual users, collect feedback, improve the development experience, and iterate towards a stable release.

**Current direction:**

`Advanced RAG` → `Rust Migration` → `Open Beta` → `Public Release`

---

<div align="center">

**Buildex — AI That Helps You Build, Not Copy.**

*First Prize · Computer Science Stream · MVJ Project Expo 2026*

</div>

---

# 02 — OTHER ENGINEERING WORK

### Applied AI & Intelligent Systems

Exploring practical applications of machine learning, retrieval systems, LLMs, and agentic workflows.

- RAG pipelines and document intelligence.
- LLM-powered applications.
- AI agents and multi-agent architectures.
- Computer vision and machine learning.

### Full-Stack & Mobile Engineering

Building complete products, from frontend experiences to backend infrastructure.

- React, Next.js and Vite.
- Django, FastAPI and Express.
- React Native and Expo.
- PostgreSQL, MongoDB and Firebase.
- Linux, Nginx, Gunicorn and cloud deployment.

---

# 03 — TECHNICAL TOOLKIT

| Domain | Stack |
|---|---|
| Languages | Python · C · C++ · Java · JavaScript · TypeScript · Go · SQL |
| AI / ML | Scikit-learn · NumPy · Pandas · Computer Vision |
| LLM Engineering | RAG · LangChain · LangGraph · LLM APIs |
| Frontend | React · Next.js · Vite · Tailwind CSS |
| Backend | Django · FastAPI · Express.js |
| Mobile | React Native · Expo |
| Databases | PostgreSQL · MongoDB · SQLite · Firebase |
| Cloud / DevOps | AWS · Azure · Linux · Nginx · Gunicorn |
| Tools | Git · GitHub · Figma · VS Code |

---

# 04 — LEADERSHIP & COMMUNITY

### President — Tensor Club, MVJCE

Leading a student technical community focused on practical AI/ML learning and collaborative engineering.

- Organizing technical workshops and hands-on sessions.
- Encouraging project-based learning.
- Exploring agentic AI, multi-agent systems, and machine learning.
- Helping students move from theoretical knowledge to working implementations.

---

# 05 — CURRENTLY BUILDING

```text
[01] BUILDEX
     Advanced RAG · Rust migration · Open Beta

[02] AI ENGINEERING
     Retrieval systems · Agentic workflows · LLM applications

[03] PRODUCT ENGINEERING
     Full-stack applications · Mobile · Cloud infrastructure

[04] DEVELOPER EXPERIENCE
     Intelligent tools · Code understanding · Guided learning
```

---

<div align="center">

### Let's build something meaningful.

[GitHub](https://github.com/md-Yusha) · [LinkedIn](https://linkedin.com/in/md-yusha0001) · [Portfolio](https://yusha.me)

<sub>Understand deeply. Engineer thoughtfully. Build continuously.</sub>

</div>
