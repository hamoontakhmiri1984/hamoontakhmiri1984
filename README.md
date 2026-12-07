<p align="center">
  <img
    src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=28&duration=3500&pause=1000&color=00F7FF&center=true&vCenter=true&width=950&lines=Hi+there+%F0%9F%91%8B+I'm+Hamoon;Full-Stack+Software+Developer;React+%26+TypeScript+%7C+Node.js+%7C+C%23+%2F+.NET"
    alt="Hi, I'm Hamoon — Full-Stack Software Developer"
  />
</p>

---

## About Me

Full-stack developer with **[ADD: X years]** of professional experience building web applications, APIs, and data-backed systems. My public work includes an examination platform with server-authoritative exam timing, question snapshots, role-based access, Redis-backed attempt coordination, and automated CI checks. My work spans **[ADD: the responsibilities you personally own — for example, system design, API development, data modeling, code review, mentoring, or deployments]**. I also work with C#/.NET and SQL Server; this experience is not yet represented by a public .NET project in my portfolio.

---

## Technical Stack

**<img src="https://img.shields.io/badge/🎨_FRONTEND-0EA5E9?style=for-the-badge" alt="Frontend" />**
<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=222222" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Query" />
  <img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge" alt="Zustand" />
</p>

**<img src="https://img.shields.io/badge/⚙️_BACKEND-7C3AED?style=for-the-badge" alt="Backend" />**
<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/C%23%20%2F%20ASP.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="C# / ASP.NET" />
</p>

**<img src="https://img.shields.io/badge/🗄️_DATA-F59E0B?style=for-the-badge" alt="Data" />**
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="Entity Framework Core" />
</p>

**<img src="https://img.shields.io/badge/🚀_DEVOPS-16A34A?style=for-the-badge" alt="DevOps" />**
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

<sub>The public repositories demonstrate the React/TypeScript, Node/Express, PostgreSQL/Prisma, Redis, Docker, and CI parts of this stack. The C#/.NET and SQL Server experience is listed as additional experience and is not yet backed by a public portfolio project.</sub>

---

## Featured Project

### Online Exam Platform

A role-based examination system for administrators, instructors, and students, covering question-bank management, scheduled exams, timed attempts, grading, and reporting.

**Engineering decisions**

- **Server-owned exam lifecycle:** The API controls exam timing, expiration, answer revisions, and attempt completion. This prevents the browser clock from being the authority for exam results.
- **Question snapshots:** Exam questions store snapshots of their text, options, and correct answer. Later changes to the source question bank therefore do not silently rewrite an existing exam.
- **Attempt integrity:** A unique exam/student constraint prevents duplicate attempts. Answer revisions allow the server to reject stale autosave updates.
- **Redis coordination:** Redis-backed client leases coordinate access to an active attempt and restrict competing browser-tab sessions. Redis is also part of the session and rate-limit infrastructure; it is not described as a generic cache for all application data.
- **Relational persistence:** PostgreSQL and Prisma migrations manage users, roles, groups, exams, attempts, subscriptions, notifications, and support records.
- **Delivery checks:** GitHub Actions runs database migrations, client and server builds, linting, tests, browser and accessibility checks, Docker builds, and Compose smoke checks.

**Stack:** React 19, TypeScript, Vite, Tailwind CSS 4, Node.js 22, Express, PostgreSQL, Prisma, Redis, MinIO, Docker Compose.

**Repository:** [hamoontakhmiri1984/online-exam-v1](https://github.com/hamoontakhmiri1984/online-exam-v1)

**Live demo:** [ADD: verified public deployment URL, or remove this line if no public deployment is available]

---

## Additional Project — Frontend Case Study

### React Product Store

A client-side product catalogue built against the public DummyJSON API. It is included as a focused frontend case study, not presented as a full-stack commerce system.

**Technical decisions**

- TanStack Query uses centralized query keys, a 60-second stale time, and `keepPreviousData` for paginated product queries.
- Search, sorting, filters, and pagination are managed in a custom hook and synchronized with URL query parameters. Search input is debounced before query state changes.
- Zustand persists only cart items. Totals are derived with selectors rather than stored as duplicate state.
- API access is isolated in a service module, separate from UI components.

**Stack:** React 19.2, TypeScript, Vite 7, Tailwind CSS 4, TanStack Query 5, Zustand 5, Axios, Material UI.

**Repository:** [hamoontakhmiri1984/react-product-store](https://github.com/hamoontakhmiri1984/react-product-store)

**Live demo:** [VERIFY: https://react-product-store-zeta.vercel.app/ before publishing as an active demo]

---

## GitHub Activity

<p align="center">
  <img
    height="180"
    src="./profile/stats.svg"
    alt="GitHub profile statistics"
  />
  <img
    height="180"
    src="./profile/languages.svg"
    alt="Programming languages across public repositories"
  />
</p>

---

## Contact

<p align="left">
  <a href="mailto:hamoon.takhmiri1984@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/hamoontakhmiri1984">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>
