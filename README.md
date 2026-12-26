<div align="center">

<img width="100%" alt="Vamshi Shanmukh Nath Seleswaram. Engineering the path from intent to action." src="https://capsule-render.vercel.app/api?type=waving&section=header&height=240&color=0:E0F7FF,50:BAE6FD,100:67E8F9&text=Vamshi%20Shanmukh%20Nath%20Seleswaram&fontSize=38&fontColor=0A1F44&fontAlignY=36&desc=Engineering%20the%20path%20from%20intent%20to%20action&descSize=20&descAlignY=55&animation=fadeIn" />

### I build software for the work that keeps a business moving.

**CTO at Kernn Automations Private Limited**<br/>
Software engineer, AI systems builder and entrepreneur

[The idea](#intent-in-controlled-action-out) &nbsp;&nbsp; [The products](#what-im-building) &nbsp;&nbsp; [The system](#one-system-every-layer) &nbsp;&nbsp; [The people](#building-builders)

</div>

<br/>

Stock has to be counted. People have to be onboarded. Reports have to be right. I work where those everyday operations meet architecture, APIs, databases, cloud infrastructure and AI, and I stay with a problem from the first product decision to the production bug.

<br/>

## Intent in. Controlled action out.

**Prompt AI**, which we are developing, asks a simple question: *what if people could tell their ERP what they need, in their own words?*

Understanding the sentence is only the start. An action inside a business system also has to be permitted, valid and checkable. This is the path I design for:

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Segoe UI, Helvetica, Arial, sans-serif","lineColor":"#0891B2","primaryTextColor":"#0A1F44","edgeLabelBackground":"#E0F7FF","tertiaryTextColor":"#0A1F44"}}}%%
flowchart TB
    A(["“Add a new employee”"]) --> B["<b>Understand</b><br/>turn words into a structured request"]
    B --> C{"Permitted?"}
    C -- yes --> D{"Complete<br/>and valid?"}
    C -- no --> X["<b>Stop</b><br/>explain why"]
    D -- no --> Q["<b>Ask</b><br/>for what is missing"]
    Q --> B
    D -- yes --> E["<b>Act</b><br/>through controlled ERP operations"]
    E --> F(["<b>Verify and report</b><br/>show what actually changed"])

    classDef intent fill:#0A1F44,stroke:#22D3EE,stroke-width:3px,color:#FFFFFF
    classDef step fill:#E0F7FF,stroke:#0891B2,stroke-width:2px,color:#0A1F44
    classDef gate fill:#FFFFFF,stroke:#0891B2,stroke-width:2px,color:#0A1F44
    classDef halt fill:#FFFFFF,stroke:#0A1F44,stroke-width:2px,stroke-dasharray:5 4,color:#0A1F44
    classDef done fill:#67E8F9,stroke:#0A1F44,stroke-width:2px,color:#0A1F44
    class A intent
    class B,E step
    class C,D gate
    class X,Q halt
    class F done
```

<sub>An illustration of the design approach, not a record of shipped behaviour.</sub>

<br/>

## What I’m building

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Segoe UI, Helvetica, Arial, sans-serif","lineColor":"#0891B2","primaryTextColor":"#0A1F44","titleColor":"#0A1F44","edgeLabelBackground":"#E0F7FF","tertiaryColor":"#E0F7FF","tertiaryTextColor":"#0A1F44"}}}%%
flowchart TB
    AI(["<b>Prompt AI</b><br/>natural-language layer"])
    AI -. designed to sit over .-> ERP

    subgraph KERNN["Kernn Automations"]
        direction TB
        ERP["<b>ERP Opscale</b><br/>dairy and feeds operations"]
        MORE["<b>Other ERP directions</b><br/>sales, school, gym, hospital"]
        ERP ~~~ MORE
    end

    classDef layer fill:#0A1F44,stroke:#22D3EE,stroke-width:3px,color:#FFFFFF
    classDef core fill:#67E8F9,stroke:#0A1F44,stroke-width:2px,color:#0A1F44
    classDef next fill:#FFFFFF,stroke:#0891B2,stroke-width:2px,stroke-dasharray:5 4,color:#0A1F44
    class AI layer
    class ERP core
    class MORE next
    style KERNN fill:#F0FBFF,stroke:#7DD3FC,stroke-width:2px,color:#0A1F44
```

### ERP Opscale
Business software for **dairy farm and feeds** operations, built around connecting HR, inventory, supply chain and day-to-day processes in one place.

### Prompt AI
Applied AI for ERP work: generating reports, adding employees and retrieving operational information through plain-language requests. *In development.*

### Kernn Automations
As CTO, I help shape what we build and how it reaches clients: architecture, deployment, licensing, support and the cost of keeping it all running. The company holds **DPIIT recognition**.

### Novathon
A student innovation and hackathon initiative that needs more than code: a website, an ambassador portal, college outreach, sponsorship development and a community worth joining.

> **Next on the calendar:** Novathon Hackathon 2027, planned for **27–28 February 2027** in **Hyderabad**.

<br/>

## One system, every layer

A feature is finished when it works all the way down, for the right person, on real data.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Segoe UI, Helvetica, Arial, sans-serif","lineColor":"#0891B2","primaryTextColor":"#0A1F44"}}}%%
flowchart TB
    U["<b>People and workflows</b><br/>the problem worth solving"]
    I["<b>Interfaces</b><br/>web and mobile"]
    L["<b>Application logic</b><br/>APIs, roles, business rules"]
    D[("<b>Data</b><br/>models, migrations, recovery")]
    C["<b>Infrastructure</b><br/>deployment, domains, cost"]
    AI(["<b>Intelligence</b><br/>LLMs, RAG, MCP, agents"])

    U --> I --> L --> D --> C
    AI <--> L

    classDef a fill:#FFFFFF,stroke:#0891B2,stroke-width:2px,color:#0A1F44
    classDef b fill:#E0F7FF,stroke:#0891B2,stroke-width:2px,color:#0A1F44
    classDef c fill:#BAE6FD,stroke:#0891B2,stroke-width:2px,color:#0A1F44
    classDef d fill:#7DD3FC,stroke:#0A1F44,stroke-width:2px,color:#0A1F44
    classDef e fill:#0A1F44,stroke:#22D3EE,stroke-width:3px,color:#FFFFFF
    class U a
    class I b
    class L c
    class D d
    class C,AI e
```

### The toolkit, by job

**Shape the interface**

<img alt="React, Vite, JavaScript, TypeScript, Tailwind CSS, Material UI, Flutter" src="https://skillicons.dev/icons?i=react,vite,js,ts,tailwind,materialui,flutter&theme=light&perline=7" height="40" />

**Run the logic**

<img alt="Python, Django, Node.js, Express" src="https://skillicons.dev/icons?i=python,django,nodejs,express&theme=light" height="40" />

**Keep the data**

<img alt="PostgreSQL, Sequelize, MongoDB, Redis" src="https://skillicons.dev/icons?i=postgres,sequelize,mongodb,redis&theme=light" height="40" />

**Ship and operate**

<img alt="Azure, Google Cloud, Vercel, Cloudflare, Git, GitHub, Postman" src="https://skillicons.dev/icons?i=azure,gcp,vercel,cloudflare,git,github,postman&theme=light&perline=7" height="40" />

<br/>

<details>
<summary><b>Field notes: problems that don’t show up in a demo</b></summary>
<br/>

| The problem | The work |
| :-- | :-- |
| Multi-gigabyte database dumps | Planning restores, including what high-volume data can safely stay behind |
| PostgreSQL version and extension mismatches | Investigating compatibility during migrations |
| Many interdependent Sequelize models | Working through migration planning |
| Identity and integration | JWT sessions, bcrypt hashing, Microsoft Graph troubleshooting |
| Startup-sized budgets | Weighing hosting choices against reliability and team capacity |

</details>

<br/>

## Building builders

**A 12-week Full Stack Developer Internship at Kernn.** I designed and lead a programme where learning ends in a working project:

> **Frontend** → **Backend** → **Databases** → **Authentication** → **Deployment** → **Final project**

**Community.** I have served as President of the **Alan Turing Club**, and Novathon carries the same instinct further: give students a place to build, collaborate and be seen.

<br/>

## How I aim to build

| Choose | over |
| :-- | :-- |
| **Original thinking** | imitation |
| **Connected systems** | isolated fixes |
| **Automation** | repetitive effort |
| **Useful impact** | vanity metrics |
| **Continuous learning** | standing still |

<br/>

## Foundation

**B.Tech in Computer Science and Engineering (AI and ML)**<br/>
Malla Reddy University, class of 2024, CGPA 8.5 / 10

<br/>

<div align="center">

### The best software gives people their attention back.

If you are working on business systems, applied AI or student innovation,<br/>
I would like to hear what you are building.

**[@Shanmukh-Nath](https://github.com/Shanmukh-Nath)**

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=130&color=0:E0F7FF,50:BAE6FD,100:67E8F9" />

</div>
