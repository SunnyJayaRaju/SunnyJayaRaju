<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/typing.svg">
    <img src="assets/typing-light.svg" alt="MaveRick, Apigee Developer, API Security Enthusiast" width="500">
  </picture>
</div>

<div align="center">
  <h3><i>"Crafting clean code at 2 AM with lo-fi beats and a debugger light."</i></h3>
</div>

---

## 👋 Quick Intro
I'm focused on how systems communicate through **APIs, Gateways, and Integration Patterns**. Most of my work is around **Apigee** and **API Security**, where I aim to blend enterprise design with hands-on experimentation. I break things, fix them, and document the path so it scales for others too.

> **Current focus:** Apigee X, OAuth2 identity flows, and CI/CD automation.  
> Building proxies is one thing. Building them to be **secure**, **reliable**, and **scalable** is the real craft.

---

## 🚀 Featured Projects
_All implementations live inside the **[Apigee-Lab](https://github.com/SunnyJayaRaju/Apigee-Lab)** monorepo._

### 🛡️ **1. Weather Shield Gateway (Enterprise Security Layer)**
A secure, optimized gateway for handling weather API traffic.  
* Added **JWT authentication** and **Spike Arrest** to protect routes.  
* Reduced backend load with response caching (600-second global cache).  
* Enforced a Silver-tier monthly quota (5,000 requests/month).  

**Technologies:** `Apigee X` `JWT` `Caching Policies` `Spike Arrest` `FaultRules`

---

### 🏦 **2. Secure Bank Access (OAuth 2.0 Identity Flows)**
A mock banking API built to demonstrate clean identity and access management.  
* Implemented **Client Credentials Flow** for machine-to-machine security.  
* Designed **Conditional Proxy Flows** separating public and protected routes.  
* Implemented OAuth 2.0 Client Credentials with conditional public/protected flows.  

**Technologies:** `Apigee X` `OAuth 2.0` `Client Credentials` `Conditional Flows`

---

### 🛒 **3. Retail Mesh Orchestrator (Microservices Aggregation)**
A composition layer for consolidating multiple backend responses into a single payload.  
* Used a Service Callout to fetch inventory data.  
* Applied a JavaScript policy to merge JSON responses.  

**Technologies:** `Apigee X` `JavaScript Policy` `Service Callout` `JSON Mashup` `API Composition`

---

### 🤖 **4. Apigee DevOps Pipeline (Full CI/CD Automation)**
A continuous delivery setup for API proxies.  
* Built GitHub Actions workflows to lint, package, and version proxies.  
* Integrated `apigeelint` to catch structural and policy errors before merge.  
* Added artifact staging for controlled deployments.  

**Technologies:** `GitHub Actions` `Apigeelint` `Bash` `CI/CD`

---

### 🔐 **5. Security Governance (Shared Flows)**
A centralized security module for global policy enforcement.  
* Built reusable **Shared Flows** to standardize logic across proxies.  
* Enforced a shared Spike Arrest (100pm) via FlowCallout; security headers are set by a separate AssignMessage in the Weather Shield proxy.  
* Decoupled governance rules from individual proxy logic.  

**Technologies:** `Apigee X` `Shared Flows` `FlowCallout` `Traffic Management`

---

## 🧠 Knowledge Base

### 📘 **[Curious-Explorer](https://github.com/SunnyJayaRaju/Curious-Explorer)**
A structured technical notebook.  
* **Concepts:** OAuth, JWT, reverse proxies, governance.  
* **Bug Log:** Real-world debugging notes from experiments.  
* **Notes:** concept notes and troubleshooting write-ups.

### 🌐 **[Live Portfolio](https://sunnyjayaraju.github.io)**
Clean, semantic HTML portfolio deployed via GitHub Pages.

---

## 🧰 Skills & Tools
**Apigee | OAuth2 | JWT | CI/CD | GitHub Actions | JavaScript**

<div align="left">
  <img src="https://img.shields.io/badge/Apigee-Developer-EA4335?style=flat-square&logo=googlecloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Security-OAuth2_%26_JWT-blue?style=flat-square&logo=security&logoColor=white" />
  <img src="https://img.shields.io/badge/DevOps-GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=flat-square&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
</div>

---

## 🎯 What's Next?
1. Standardizing security logic through **Shared Flows**.  
2. Exploring **advanced traffic management** and priority-based rate limiting.  
3. Designing **Developer Portals** for API consumer onboarding.  

---

## 📣 Let's Collaborate
If you work with **Apigee, Kong, or any other API gateway**, I'd be glad to connect.  
* Star the repos if they help.  
* If you see a cleaner way to design a flow or policy, feel free to open a PR.

---

## 📬 Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/SunnyJayaRajuKummu) - [![Email](https://img.shields.io/badge/Email-Say%20Hi-green?logo=gmail)](mailto:SunnyJayaRajuKummu@gmail.com)

---

<div align="left">
  <i>✨ I learn in public because it keeps me curious and accountable. Every commit, even the messy ones, moves the needle.</i>
</div>
