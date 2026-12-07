<a href="https://arjun-portfolio-pm.vercel.app"><img src="https://arjun-portfolio-pm.vercel.app/gh/banner.svg?v=3" alt="Arjun Dahiya, product manager in Dallas-Fort Worth. Open to PM and AI PM roles." width="100%"></a>

<p align="center">
<a href="https://arjun-portfolio-pm.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Case_studies-16233F?style=for-the-badge" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/arjundahiya2702"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://arjun-portfolio-pm.vercel.app/Arjun-Dahiya-CV.pdf"><img src="https://img.shields.io/badge/CV-Download_PDF-F25C2A?style=for-the-badge" alt="Download CV"></a>
<a href="mailto:arjundahiya.dahiya@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hello-444444?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I'm a product manager who has worked from the first user interview to the release checklist. At Sports Excitement I was the only PM on a student-facing iOS app, with 12 engineers and 6 QA, and we shipped the closed beta a month early. At TekRiders I helped design offline card payments for ships that lose internet at sea. Now I build AI products around one question: **should a rule, a model or a person handle this piece of work?**

<img src="https://arjun-portfolio-pm.vercel.app/gh/metrics.svg?v=3" alt="25% ahead of plan. 8 of 10 beta testers completed document upload. 5,000+ on the waitlist. 99.9% transaction reliability in staged testing." width="100%">

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=3" width="100%" alt="">

## Case studies

Click any card for the full write-up: the research, the decisions I made and what I gave up, the architecture, and the numbers.

<p align="center">
<a href="https://arjun-portfolio-pm.vercel.app/#spex-onboarding"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-01.svg?v=3" alt="SPEX onboarding case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#applyiq"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-02.svg?v=3" alt="ApplyIQ case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#insightlens"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-03.svg?v=3" alt="InsightLens case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#ticket-router"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-04.svg?v=3" alt="Cost-aware ticket router case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#signalsync"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-05.svg?v=3" alt="SignalSync case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#field-assistant"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-06.svg?v=3" alt="Offline-first field assistant case study" width="49%"></a>
</p>

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=3" width="100%" alt="">

## Where I've worked

<img src="https://arjun-portfolio-pm.vercel.app/gh/timeline.svg?v=3" alt="Logisoft 2023: 20% fewer support tickets. TekRiders 2024 to 2025: 99.9% offline payment reliability. SPEX 2025: closed iOS beta 25% early. Now: MBA in Applied AI and building AI products." width="100%">

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=3" width="100%" alt="">

## How I think about AI products

The cheapest reliable option goes first, every decision is logged, and a person gets anything the system isn't sure about.

```mermaid
flowchart LR
    A[New request] --> B{Rule matches?}
    B -- yes --> R[Resolve with a rule<br/>no model cost]
    B -- no --> C{Small model<br/>confident?}
    C -- yes --> S[Resolve with<br/>a small model]
    C -- no --> D{Frontier model<br/>confident?}
    D -- yes --> F[Resolve with<br/>a frontier model]
    D -- no --> P[Send to a person<br/>with the full trace]
    R & S & F & P --> L[(Decision log:<br/>route, confidence,<br/>cost, latency)]
```

Before anything ships I write down the bar it has to clear: accuracy per route, escalation rate, cost per 1,000 requests and p95 latency.

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=3" width="100%" alt="">

## What people say

> "Arjun is the rare PM who combines strategic thinking with hands on execution. He's data-driven without losing sight of the user, and he communicates in a way that gets engineers, designers, and business stakeholders all moving in the same direction."
>
> **Angel G. Trujillo**, CEO, Sports Excitement, who managed me directly

More recommendations are on [my LinkedIn](https://www.linkedin.com/in/arjundahiya2702/details/recommendations/).

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=3" width="100%" alt="">

## Toolkit

**Product:** discovery and JTBD interviews, PRDs, user stories and acceptance criteria, RICE, roadmaps, Scrum, A/B testing, funnel and cohort analysis

**AI:** RAG, embeddings, LLM evaluation sets, confidence thresholds, human review queues, prompt and output schemas

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/Gemini_API-1A73E8?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API">
<img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude">
<img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" alt="Jira">
<img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white" alt="Figma">
<img src="https://img.shields.io/badge/Mixpanel-7856FF?style=flat-square&logo=mixpanel&logoColor=white" alt="Mixpanel">
<img src="https://img.shields.io/badge/Zapier-FF4F00?style=flat-square&logo=zapier&logoColor=white" alt="Zapier">
<img src="https://img.shields.io/badge/Slack_API-4A154B?style=flat-square&logo=slack&logoColor=white" alt="Slack API">
</p>

## Education

**MBA, Applied Artificial Intelligence**, Westcliff University. 4.0 GPA, GLIDE Scholar, expected March 2027<br>
**M.S., Project Management**, St. Francis College, Brooklyn<br>
**B.Tech, Biomedical Engineering (AI and ML)**, DCRUST

McKinsey Forward Program · Aspire Leaders Program · Oracle Cloud Infrastructure AI Foundations · Google and Kaggle AI Agents Intensive

<a href="mailto:arjundahiya.dahiya@gmail.com"><img src="https://arjun-portfolio-pm.vercel.app/gh/footer.svg?v=3" alt="Thanks for stopping by. Open to PM and AI PM roles in Dallas-Fort Worth." width="100%"></a>
