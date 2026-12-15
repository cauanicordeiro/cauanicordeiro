<div align="center">

<img src="banner.png" alt="Cauani Cordeiro — Full-Stack Engineering" width="100%" />

<img src="./bruxinha.svg" alt="Bruxinha voando" width="100%" />


<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2600&pause=900&color=A8C686&center=true&vCenter=true&width=720&lines=Real-time+systems+that+stay+correct+under+load;Race+conditions+eliminated%2C+not+hidden;Authorization+on+the+server.+Always.;Tests+that+can+actually+fail" alt="Typing SVG" />

**English** · [Português (Brasil)](README.pt-BR.md)

</div>

## Full-stack engineer building real-time systems


I design and ship production systems where correctness under concurrency is not optional: multi-provider messaging pipelines, real-time presence, and authorization enforced on the server. Today I build a multi-tenant customer-service platform used by **1,500+ users across 100+ companies, processing ~10M messages/month**.

`TypeScript` · `Node.js` · `React` · `PostgreSQL` · `Socket.io` · `RabbitMQ` · `Docker`

---

## Featured engineering

### 01 · Messaging pipeline — race condition eliminated `PRODUCTION`

Two writers raced on the same conversation record: provider webhooks (Meta / Z-API) and the REST API. Under load, last-write-wins corrupted state. I replaced the read-modify-write path with an **atomic upsert**, making ingestion idempotent regardless of arrival order, and proved it with **mutation testing** — the suite fails if the guard is removed.

![Messaging architecture](arquitetura-mensageria.png)

**Decisions:** single-writer semantics at the database · idempotency keys on ingestion · authorization checked server-side before any state transition.

### 02 · Server-side authorization — trust nothing from the client `PRODUCTION`

Feature access was previously gated in the UI. I moved enforcement to the API: every protected route validates the caller's entitlements server-side and returns **403** on violation, covered by **300+ automated tests** including negative cases. Migrations are idempotent, so deploys are safe to re-run.

### 03 · Work schedules, end to end `PRODUCTION`

Shift management across the full stack: schedule modeling in PostgreSQL, automatic disconnect at shift end, and admin-controlled release before an operator can reconnect. Shipped with **EXPLAIN-validated queries** and strict multi-tenant isolation — no tenant can read or mutate another tenant's data.

---

## Selected systems

| System | What it proves | Stack |
|---|---|---|
| [DevChat](https://github.com/cauanicordeiro/devchat) | Real-time chat: presence, typing, history — 5/5 integration tests incl. two-client realtime | Socket.io · Node · React |
| [MiniBank API](https://github.com/cauanicordeiro/minibank-api) | Atomic transfers under concurrency: pessimistic locking, deadlock-safe ordering, rollback — 17 tests | Java · Spring Boot |
| [HelpDesk](https://github.com/cauanicordeiro/helpdesk) | 3-role ticketing (admin/technician/client), server-recalculated pricing, uploads — 36 tests | React · TypeScript · Prisma |
| [Gerenciador de Tarefas](https://github.com/cauanicordeiro/gerenciador-de-tarefas) | Teams, role-based permissions, transactional task history — 22 tests | Node · TypeScript · Prisma |
| [Quiz de Programação](https://github.com/cauanicordeiro/quiz-programming) | JWT auth, auto-seeded question bank, deployed end to end | React · Express · SQLite |

## Engineering principles

- **Correctness first.** If a race exists, the system is wrong — fix the write path, not the symptom.
- **Authorization lives on the server.** The client is a rendering layer, never a security boundary.
- **Tests must be able to fail.** Mutation testing and negative cases over coverage theater.
- **Measure before optimizing.** `EXPLAIN` before indexes, evidence before claims.

## Beyond the code

I teach programming to **57K+ people** across Instagram and TikTok — systems thinking, backend engineering, and the unglamorous parts of shipping software.

[LinkedIn](https://www.linkedin.com/in/cauanicordeiro/) · [Instagram](https://www.instagram.com/caucode_) · [TikTok](https://www.tiktok.com/@cau.ani)



## Interface, UX & accessibility

Backend rigor means little if the interface fights the user. Every system above ships with an interface designed, not decorated:

- **Design system first** — one token set (color, type scale, 8px spacing grid, radii) reused across projects, with dark and light themes.
- **WCAG-audited palette** — measured contrast ratios, not vibes: primary text 13.8:1 (AAA), accent on dark 10.2:1 (AAA), muted text 6.8:1 (AA). In light mode, yellow is never text on cream — it fails, so it is used only as a fill with dark text.
- **Usability defaults** — 44px touch targets, visible 2px focus rings, 16px base type, full interactive states (hover, focus, disabled, loading, empty, error), and `prefers-reduced-motion` respected.
- **Honest feedback** — server-recalculated totals, permission-aware screens (actions you cannot take are not rendered), and error states that explain what happened and what to do next.
- **This profile itself** — descriptive alt text on every image, semantic heading hierarchy, dark/light-aware graphics, and links that say where they go.

## Activity

<img src="https://github-readme-activity-graph.vercel.app/graph?username=cauanicordeiro&theme=react-dark&bg_color=141A10&color=A8C686&line=FFC93C&point=F6F1E3&area=true&hide_border=true" alt="Contribution activity graph for the last 31 days" width="100%" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=cauanicordeiro&layout=donut&theme=dark&hide_border=true&bg_color=141A10&title_color=A8C686&text_color=F6F1E3" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=cauanicordeiro&layout=donut&hide_border=true&bg_color=F6F1E3&title_color=4A5D3A&text_color=232B1E" />
  <img alt="Most used languages donut chart" src="https://github-readme-stats.vercel.app/api/top-langs/?username=cauanicordeiro&layout=donut&theme=dark&hide_border=true&bg_color=141A10&title_color=A8C686&text_color=F6F1E3" />
</picture>

<img src="https://skillicons.dev/icons?i=ts,js,react,nodejs,postgres,mysql,java,spring,docker,git,github,vscode&perline=12" alt="Tech stack icons: TypeScript, JavaScript, React, Node.js, PostgreSQL, MySQL, Java, Spring, Docker, Git, GitHub, VS Code" />

<img src="https://komarev.com/ghpvc/?username=cauanicordeiro&color=FFC93C&style=flat-square&label=Profile+views" alt="Profile views counter" />

<details>
<summary>Psst — there is something hidden here. Open it.</summary>

<br/>

You found the easter egg. 🧹

The little witch flying under the banner is not decoration — she is the reminder that serious engineering and delight are not opposites. Race conditions eliminated, authorization on the server, tests that can actually fail... and a witch crossing the sky while it all holds.

If you are a recruiter reading this: the rigor is real, and so is the care for the person on the other side of the screen. That combination is the whole point.

</details>

## Contribution graph

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake.svg" />
  <img alt="Snake eating my contributions" src="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake.svg" />
</picture>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=cauanicordeiro&theme=dark&hide_border=true&background=141A10&ring=FFC93C&fire=FFC93C&currStreakLabel=A8C686" alt="GitHub streak" />


