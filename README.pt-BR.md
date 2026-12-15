<div align="center">

<img src="banner.png" alt="Cauani Cordeiro — Engenharia Full-Stack" width="100%" />


<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2600&pause=900&color=A8C686&center=true&vCenter=true&width=720&lines=Sistemas+em+tempo+real+corretos+sob+carga;Race+conditions+eliminadas%2C+n%C3%A3o+escondidas;Autoriza%C3%A7%C3%A3o+no+servidor.+Sempre.;Testes+que+conseguem+falhar" alt="Typing SVG" />

[English](README.md) · **Português (Brasil)**

</div>

## Engenheira full-stack construindo sistemas em tempo real

> Conhecida na comunidade como **A Bruxa do Backend**. Eu não debugo. Eu exorcizo.

Projeto e entrego sistemas em produção onde correção sob concorrência não é opcional: pipelines de mensageria multi-provider, presença em tempo real e autorização aplicada no servidor. Hoje construo uma plataforma de atendimento multi-tenant usada por **mais de 1.500 usuários em 100+ empresas, processando ~10M de mensagens/mês**.

`TypeScript` · `Node.js` · `React` · `PostgreSQL` · `Socket.io` · `RabbitMQ` · `Docker`

---

## Engenharia em destaque

### 01 · Pipeline de mensageria — race condition eliminada `PRODUÇÃO`

Dois escritores disputavam o mesmo registro de conversa: webhooks dos providers (Meta / Z-API) e a API REST. Sob carga, o "último a escrever vence" corrompia o estado. Substituí o caminho de ler-modificar-escrever por um **upsert atômico**, tornando a ingestão idempotente independente da ordem de chegada, e provei com **testes de mutação** — a suíte falha se a proteção for removida.

![Arquitetura de mensageria](arquitetura-mensageria.png)

**Decisões:** semântica de escritor único no banco · chaves de idempotência na ingestão · autorização verificada no servidor antes de qualquer transição de estado.

### 02 · Autorização server-side — nunca confie no cliente `PRODUÇÃO`

O acesso a funcionalidades era controlado na interface. Movi a aplicação para a API: toda rota protegida valida as permissões no servidor e retorna **403** em caso de violação, coberto por **300+ testes automatizados**, incluindo casos negativos. As migrations são idempotentes, então deploys podem ser repetidos com segurança.

### 03 · Horários de trabalho, ponta a ponta `PRODUÇÃO`

Gestão de turnos na stack inteira: modelagem de horários em PostgreSQL, desconexão automática ao fim do turno e liberação controlada por admin antes de o operador reconectar. Entregue com **consultas validadas por EXPLAIN** e isolamento multi-tenant rigoroso — nenhum tenant lê ou altera dados de outro.

---

## Sistemas selecionados

| Sistema | O que prova | Stack |
|---|---|---|
| [DevChat](https://github.com/cauanicordeiro/devchat) | Chat em tempo real: presença, digitação, histórico — 5/5 testes de integração, incl. dois clientes em tempo real | Socket.io · Node · React |
| [MiniBank API](https://github.com/cauanicordeiro/minibank-api) | Transferências atômicas sob concorrência: lock pessimista, ordenação anti-deadlock, rollback — 17 testes | Java · Spring Boot |
| [HelpDesk](https://github.com/cauanicordeiro/helpdesk) | Chamados com 3 perfis (admin/técnico/cliente), preços recalculados no servidor, uploads — 36 testes | React · TypeScript · Prisma |
| [Gerenciador de Tarefas](https://github.com/cauanicordeiro/gerenciador-de-tarefas) | Times, permissões por papel, histórico transacional de tarefas — 22 testes | Node · TypeScript · Prisma |
| [Quiz de Programação](https://github.com/cauanicordeiro/quiz-programming) | Autenticação JWT, banco de questões com seed automático, deploy ponta a ponta | React · Express · SQLite |

## Princípios de engenharia

- **Correção primeiro.** Se existe uma race, o sistema está errado — corrija o caminho de escrita, não o sintoma.
- **Autorização mora no servidor.** O cliente é uma camada de renderização, nunca uma fronteira de segurança.
- **Teste precisa poder falhar.** Testes de mutação e casos negativos acima de teatro de cobertura.
- **Meça antes de otimizar.** `EXPLAIN` antes de índices, evidência antes de afirmações.

## Além do código

Ensino programação para **57 mil+ pessoas** no Instagram e no TikTok — pensamento sistêmico, engenharia de backend e as partes nada glamourosas de entregar software.

[LinkedIn](https://www.linkedin.com/in/cauanicordeiro/) · [Instagram](https://www.instagram.com/caucode_) · [TikTok](https://www.tiktok.com/@cau.ani)


## Gráfico de contribuições

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake.svg" />
  <img alt="Snake eating my contributions" src="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake.svg" />
</picture>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=cauanicordeiro&theme=dark&hide_border=true&background=141A10&ring=FFC93C&fire=FFC93C&currStreakLabel=A8C686" alt="GitHub streak" />

<img src="https://github-profile-trophy.vercel.app/?username=cauanicordeiro&theme=darkhub&no-frame=true&no-bg=true&column=7" alt="GitHub trophies" />

<img src="https://github-readme-stats.vercel.app/api?username=cauanicordeiro&show_icons=true&theme=dark&hide_border=true&bg_color=141A10&title_color=A8C686&icon_color=FFC93C&text_color=F6F1E3" alt="GitHub stats" />
