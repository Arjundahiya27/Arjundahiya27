<a href="https://arjun-portfolio-pm.vercel.app"><img src="https://arjun-portfolio-pm.vercel.app/gh/banner.svg?v=4" alt="Arjun Dahiya, product manager in Dallas-Fort Worth. Open to PM and AI PM roles." width="100%"></a>

<p align="center">
<a href="https://arjun-portfolio-pm.vercel.app"><img src="https://img.shields.io/badge/Portfolio-F25C2A?style=for-the-badge" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/arjundahiya2702"><img src="https://img.shields.io/badge/LinkedIn-1A1A1A?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://arjun-portfolio-pm.vercel.app/Arjun-Dahiya-CV.pdf"><img src="https://img.shields.io/badge/CV_(PDF)-1A1A1A?style=for-the-badge" alt="CV"></a>
<a href="mailto:arjundahiya.dahiya@gmail.com"><img src="https://img.shields.io/badge/Email-1A1A1A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

Product manager in Dallas-Fort Worth. At Sports Excitement I was the only PM on a student-facing iOS app, working with 12 engineers and 6 QA, and the closed beta shipped a month ahead of plan. Before that I worked on offline card payments for ships at TekRiders. My current projects are AI products that send each task to a rule, a model or a person, based on cost and confidence.

<img src="https://arjun-portfolio-pm.vercel.app/gh/metrics.svg?v=4" alt="25% ahead of plan. 8 of 10 beta testers completed document upload. 5,000+ on the waitlist. 99.9% transaction reliability in staged testing." width="100%">

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=4" width="100%" alt="">

## Case studies

Each card opens the full write-up on my portfolio.

<p align="center">
<a href="https://arjun-portfolio-pm.vercel.app/#spex-onboarding"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-01.svg?v=4" alt="SPEX onboarding case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#applyiq"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-02.svg?v=4" alt="ApplyIQ case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#insightlens"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-03.svg?v=4" alt="InsightLens case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#ticket-router"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-04.svg?v=4" alt="Cost-aware ticket router case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#signalsync"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-05.svg?v=4" alt="SignalSync case study" width="49%"></a>
<a href="https://arjun-portfolio-pm.vercel.app/#field-assistant"><img src="https://arjun-portfolio-pm.vercel.app/gh/proj-06.svg?v=4" alt="Offline-first field assistant case study" width="49%"></a>
</p>

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=4" width="100%" alt="">

## Experience

<img src="https://arjun-portfolio-pm.vercel.app/gh/timeline.svg?v=4" alt="Logisoft 2023: 20% fewer support tickets. TekRiders 2024 to 2025: 99.9% offline payment reliability. SPEX 2025: closed iOS beta 25% early. Now: MBA in Applied AI, expected March 2027." width="100%">

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=4" width="100%" alt="">

## How my AI projects route work

A request tries the cheapest handler first and moves up only when confidence is low. Anything still uncertain goes to a person. Every route is logged with its confidence, cost and latency.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFF3EC','primaryBorderColor':'#F25C2A','primaryTextColor':'#1A1A1A','lineColor':'#8A8073','fontFamily':'Helvetica, Arial, sans-serif'}}}%%
flowchart LR
    A[New request] --> B{Rule matches?}
    B -- yes --> R[Rule<br/>no model cost]
    B -- no --> C{Small model<br/>confident?}
    C -- yes --> S[Small model]
    C -- no --> D{Frontier model<br/>confident?}
    D -- yes --> F[Frontier model]
    D -- no --> P[Person<br/>with the full trace]
    R & S & F & P --> L[(Decision log)]
```

Each project gets a written bar before release: accuracy per route, escalation rate, cost per 1,000 requests and p95 latency.

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=4" width="100%" alt="">

## Recommendation

> "Arjun is the rare PM who combines strategic thinking with hands on execution. He's data-driven without losing sight of the user, and he communicates in a way that gets engineers, designers, and business stakeholders all moving in the same direction."
>
> **Angel G. Trujillo**, CEO, Sports Excitement (my direct manager)

More on [LinkedIn](https://www.linkedin.com/in/arjundahiya2702/details/recommendations/).

<img src="https://arjun-portfolio-pm.vercel.app/gh/divider.svg?v=4" width="100%" alt="">

## Skills and tools

**Product:** JTBD interviews, PRDs, user stories and acceptance criteria, RICE, roadmaps, Scrum, A/B tests, funnel and cohort analysis

**AI:** RAG, embeddings, evaluation sets, confidence thresholds, human review queues, structured outputs

**Tools:** Python, SQL, Streamlit, Gemini API, Claude, Jira, Figma, Mixpanel, Zapier, Slack API

## Education

**MBA, Applied Artificial Intelligence**, Westcliff University. 4.0 GPA, GLIDE Scholar, expected March 2027<br>
**M.S., Project Management**, St. Francis College, Brooklyn<br>
**B.Tech, Biomedical Engineering (AI and ML)**, DCRUST

Programs: McKinsey Forward, Aspire Leaders. Certificates: Oracle Cloud Infrastructure AI Foundations, Google and Kaggle AI Agents Intensive.

<a href="mailto:arjundahiya.dahiya@gmail.com"><img src="https://arjun-portfolio-pm.vercel.app/gh/footer.svg?v=4" alt="Open to PM and AI PM roles. arjundahiya.dahiya@gmail.com" width="100%"></a>
