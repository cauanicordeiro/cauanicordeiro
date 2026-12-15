<div align="center">

<img src="banner.png" alt="Cauani Cordeiro — Full-Stack Engineering" width="100%" />


<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2600&pause=900&color=A8C686&center=true&vCenter=true&width=720&lines=A+Bruxa+do+Backend+%F0%9F%90%8D;Real-time+systems+that+stay+correct+under+load;Race+conditions+eliminated%2C+not+hidden;Authorization+on+the+server.+Always.;Tests+that+can+actually+fail" alt="Typing SVG" />

**English** · [Português (Brasil)](README.pt-BR.md)

</div>

## Full-stack engineer building real-time systems

> Known in the community as **A Bruxa do Backend** — the backend witch. I don't debug. I exorcise.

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


## Contribution graph

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake.svg" />
  <img alt="Snake eating my contributions" src="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake.svg" />
</picture>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=cauanicordeiro&theme=dark&hide_border=true&background=141A10&ring=FFC93C&fire=FFC93C&currStreakLabel=A8C686" alt="GitHub streak" />

<img src="https://github-profile-trophy.vercel.app/?username=cauanicordeiro&theme=darkhub&no-frame=true&no-bg=true&column=7" alt="GitHub trophies" />

<img src="https://github-readme-stats.vercel.app/api?username=cauanicordeiro&show_icons=true&theme=dark&hide_border=true&bg_color=141A10&title_color=A8C686&icon_color=FFC93C&text_color=F6F1E3" alt="GitHub stats" />
