<!--
  GitHub profile README for NebulaScout (Richard Kabi)
  Palette: navy #0D1B2A · cyan #22D3EE · deep teal #0E7490 · text #E6EDF3
  Animation: the typing line below the header is the only moving element. Keep it that way.
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=170&section=header&color=0:0D1B2A,100:0E7490&text=Richard%20Kabi&fontColor=E6EDF3&fontSize=52&fontAlignY=36&desc=Software%20Developer%20%C2%B7%20DevOps%20%26%20Infrastructure%20%C2%B7%20IT%20Support&descSize=16&descAlignY=58" width="100%" alt="Richard Kabi: Software Developer, DevOps and Infrastructure, IT Support" />

<a href="#featured-projects">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3200&pause=1400&color=22D3EE&center=true&vCenter=true&width=560&height=32&lines=Building+full-stack+apps+with+Django+%26+Next.js;Automating+deployments+with+Docker%2C+Jenkins+%26+Terraform;Fixing+what+breaks%3A+code%2C+servers+or+hardware" alt="Building full-stack apps with Django and Next.js. Automating deployments with Docker, Jenkins and Terraform. Fixing what breaks: code, servers or hardware." />
</a>

**Building software, automating infrastructure, and solving real-world technology problems.**

📍 Nairobi, Kenya &nbsp;·&nbsp; 💼 Software Engineer &nbsp;·&nbsp; 📫 [kabirichard27@gmail.com](mailto:kabirichard27@gmail.com)

</div>

---

## 👋 About me

I'm a software developer who likes to understand the whole path a feature takes, from the database schema and the API to the UI, the container it ships in and the server it runs on.


I come at problems practically. I reproduce the issue, read the logs, fix the cause rather than the symptom, then automate the fix so it stays fixed. I'm early in my career and deliberately taking on work that stretches me.

---

## 🧭 What I do

| | Area | In practice |
|:-:|---|---|
| 🧱 | **Software Engineering** | Full-stack applications, REST APIs, authentication and RBAC, database design, and responsive UIs. |
| ⚙️ | **DevOps & Infrastructure** | Containerising apps, building CI/CD pipelines, provisioning cloud resources as code, and making deployments repeatable and recoverable. |
| 🛠️ | **IT Support & Systems** | Diagnosing and repairing computers and laptops, OS and software setup, and networking fundamentals. |

---

<a id="featured-projects"></a>
## 🚀 Featured projects

### 🗂️ TeamTrack: team collaboration and project management platform

A **Django REST Framework** backend that helps software teams organise projects, assign tasks and track progress, plus a separate **React** frontend that consumes it.

The engineering challenge was **access control**. Users hold different roles across projects, so permissions are enforced per role and per project rather than with a simple admin/non-admin flag.

- 🔐 JWT authentication with token refresh and secure logout
- 🛡️ Role-based access control, seeded with a custom `init_roles` management command
- 📋 Projects, tasks and team membership modelled with nested relationships
- 🧾 A dedicated audit app that records user actions, surfaced in an admin dashboard
- 🔄 A versioned API (`/api/v1`) so the frontend and backend can evolve independently

`Python` `Django` `DRF` `Simple JWT` `MySQL` `Docker` · Frontend: `React` `Vite` `TanStack Query` `Zod`

**[Backend repo →](https://github.com/NebulaScout/TeamTrack)** &nbsp;·&nbsp; **[Frontend repo →](https://github.com/NebulaScout/TeamTrack-frontend)** &nbsp;·&nbsp; **[Live frontend →](https://team-track-frontend-swart.vercel.app)**

<br>

### 🤖 DevAssist.ai: AI debugging companion

You paste in a stack trace, log or config file (Docker, Django, Nginx and so on) and get a structured diagnosis back: the **likely root cause**, a **fix shown as a before/after diff**, and a plain-language **explanation of why it works**.

Rather than sending one large prompt, it runs a **three-stage streaming pipeline** (Analyze → Generate Fix → Explain). Each model response is **validated against Zod schemas** before it reaches the UI, so malformed AI output never breaks the interface. The provider layer can use either OpenAI or Groq.

`Next.js` `React` `TypeScript` `Tailwind CSS` `Zod` `OpenAI / Groq`

**[Try it live →](https://ai-devassist.vercel.app)** &nbsp;·&nbsp; **[Repository →](https://github.com/NebulaScout/DevAssist.ai)**

<br>

### 🌱 KijaniKiosk: DevOps foundation and deployment pipeline

A hands-on DevOps project that takes a small multi-service app (API, payments and logs) from manually configured servers to an automated, observable deployment pipeline.

- 🏗️ **Infrastructure as code:** Terraform modules for AWS servers and security groups; Ansible roles for systemd services, log rotation and server hardening
- 🔁 **CI/CD:** a Jenkins pipeline plus Bash scripts for deploying, pushing to the registry, post-deploy monitoring and rollback
- 🐳 **Containers:** a multi-stage production image that **cut the image size from 619 MB to 50.6 MB**
- 🔵🟢 **Blue/green releases:** traffic switching with rollback evidence and a written post-incident review
- ☸️ **Kubernetes on Minikube:** Kustomize overlays for staging and production; a failed pod was **replaced automatically in about 3 seconds** in testing
- 📈 **Observability:** an error-rate alert built on Prometheus (kube-prometheus-stack)

`Linux` `Bash` `Terraform` `Ansible` `Jenkins` `Docker` `Kubernetes` `Prometheus` `AWS`

**[Repository →](https://github.com/NebulaScout/kijanikiosk-devops-foundation)**

<br>

---

## 🧰 Tech stack

**Use regularly**

<img src="https://skillicons.dev/icons?i=python,django,ts,js,react,nextjs,tailwind,html,css&perline=9" alt="Python, Django, TypeScript, JavaScript, React, Next.js, Tailwind CSS, HTML, CSS" />
<br>
<img src="https://skillicons.dev/icons?i=postgres,mysql,linux,bash,docker,git,github,postman,vscode&perline=9" alt="PostgreSQL, MySQL, Linux, Bash, Docker, Git, GitHub, Postman, VS Code" />

<sub>Plus Django REST Framework, REST API design, JWT/RBAC, Bootstrap and SQL.</sub>

**Building hands-on experience with** <sub>(used in projects and at work, still deepening)</sub>

<img src="https://skillicons.dev/icons?i=go,kubernetes,jenkins,githubactions,terraform,ansible,aws,nginx,prometheus&perline=9" alt="Go, Kubernetes, Jenkins, GitHub Actions, Terraform, Ansible, AWS, Nginx, Prometheus" />

**Explored**

<img src="https://skillicons.dev/icons?i=java,spring,solidity&perline=9" alt="Java, Spring Boot, Solidity" />

---

## 🔭 Currently focused on

- **Reliable deployments:** pipelines that test, ship and roll back without someone babysitting them
- **Cloud and infrastructure as code:** going beyond tutorials with Terraform, Ansible and AWS
- **Linux and server administration:** hardening, systemd, logging and knowing what's happening on a box
- **Go:** writing infrastructure and runtime tooling
- **System design:** how real systems scale, fail and recover

---

## 📊 GitHub activity

<div align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=NebulaScout&show_icons=true&count_private=true&hide=stars&hide_border=true&bg_color=0D1B2A&title_color=22D3EE&icon_color=22D3EE&text_color=E6EDF3" alt="Richard Kabi's GitHub stats" />
  <img height="150" src="https://streak-stats.demolab.com/?user=NebulaScout&hide_border=true&background=0D1B2A&ring=22D3EE&fire=22D3EE&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=22D3EE&sideLabels=E6EDF3&dates=8B949E&stroke=1F3A4D" alt="Richard Kabi's GitHub contribution streak" />
</div>

---

## 🤝 Let's connect

I'm open to **software development**, **DevOps and infrastructure**, and **IT** roles, as well as freelance work and interesting collaborations. If you're building something, or something you run needs fixing, I'd like to hear about it.

<div align="center">

<a href="mailto:kabirichard27@gmail.com"><img src="https://img.shields.io/badge/Email-0D1B2A?style=for-the-badge&logo=gmail&logoColor=22D3EE" alt="Email Richard" /></a>
<a href="https://linkedin.com/in/richard-kabi"><img src="https://img.shields.io/badge/LinkedIn-0D1B2A?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iIzIyRDNFRSIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYTIuMDYyIDIuMDYyIDAgMSAxIDAtNC4xMjUgMi4wNjIgMi4wNjIgMCAwIDEgMCA0LjEyNXpNNy4xMTkgMjAuNDUySDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8+PC9zdmc+" alt="Richard Kabi on LinkedIn" /></a>
<a href="https://x.com/kabi__r"><img src="https://img.shields.io/badge/X-0D1B2A?style=for-the-badge&logo=x&logoColor=22D3EE" alt="Richard Kabi on X" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&section=footer&color=0:0E7490,100:0D1B2A" width="100%" alt="" />

</div>
