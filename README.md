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

**Frontend:** React 19, TypeScript, JavaScript, Vite, Tailwind CSS, TanStack Query, Zustand

**Backend:** Node.js, Express, C#, ASP.NET MVC

**Data:** PostgreSQL, Prisma, Redis, SQL Server, Entity Framework Core

**DevOps & Engineering:** Docker, Docker Compose, Git, GitHub Actions, CI

*The public repositories currently demonstrate the React/TypeScript, Node/Express, PostgreSQL/Prisma, Redis, Docker, and CI parts of this stack. The C#/.NET and SQL Server experience needs a public project example.*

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
