<div align="center">

<img src="banner.png" alt="Cauani Cordeiro — Engenharia Full-Stack" width="100%" />

<img src="./bruxinha.svg" alt="Bruxinha voando" width="100%" />


<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2600&pause=900&color=A8C686&center=true&vCenter=true&width=720&lines=Sistemas+em+tempo+real+corretos+sob+carga;Race+conditions+eliminadas%2C+n%C3%A3o+escondidas;Autoriza%C3%A7%C3%A3o+no+servidor.+Sempre.;Testes+que+conseguem+falhar" alt="Typing SVG" />

[English](README.md) · **Português (Brasil)**

</div>

## Engenheira full-stack construindo sistemas em tempo real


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



## Interface, UX & acessibilidade

Rigor de backend vale pouco se a interface briga com o usuário. Cada sistema acima entrega uma interface projetada, não decorada:

- **Design system primeiro** — um conjunto de tokens (cor, escala tipográfica, grade de espaçamento de 8px, raios) reutilizado entre projetos, com temas claro e escuro.
- **Paleta auditada por WCAG** — razões de contraste medidas, não achismo: texto principal 13,8:1 (AAA), destaque no escuro 10,2:1 (AAA), texto secundário 6,8:1 (AA). No modo claro, amarelo nunca é texto sobre creme — reprova, então só entra como preenchimento com texto escuro.
- **Padrões de usabilidade** — alvos de toque de 44px, foco visível de 2px, texto base de 16px, estados completos (hover, foco, desabilitado, carregando, vazio, erro) e `prefers-reduced-motion` respeitado.
- **Feedback honesto** — totais recalculados no servidor, telas cientes de permissão (ação que você não pode fazer não é renderizada) e erros que explicam o que aconteceu e o próximo passo.
- **Este próprio perfil** — texto alternativo descritivo em toda imagem, hierarquia semântica de títulos, gráficos cientes de tema claro/escuro e links que dizem para onde vão.

## Atividade

<img src="https://github-readme-activity-graph.vercel.app/graph?username=cauanicordeiro&theme=react-dark&bg_color=141A10&color=A8C686&line=FFC93C&point=F6F1E3&area=true&hide_border=true" alt="Gráfico de atividade de contribuições dos últimos 31 dias" width="100%" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=cauanicordeiro&layout=donut&theme=dark&hide_border=true&bg_color=141A10&title_color=A8C686&text_color=F6F1E3" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=cauanicordeiro&layout=donut&hide_border=true&bg_color=F6F1E3&title_color=4A5D3A&text_color=232B1E" />
  <img alt="Gráfico de rosca das linguagens mais usadas" src="https://github-readme-stats.vercel.app/api/top-langs/?username=cauanicordeiro&layout=donut&theme=dark&hide_border=true&bg_color=141A10&title_color=A8C686&text_color=F6F1E3" />
</picture>

<img src="https://skillicons.dev/icons?i=ts,js,react,nodejs,postgres,mysql,java,spring,docker,git,github,vscode&perline=12" alt="Ícones da stack: TypeScript, JavaScript, React, Node.js, PostgreSQL, MySQL, Java, Spring, Docker, Git, GitHub, VS Code" />

<img src="https://komarev.com/ghpvc/?username=cauanicordeiro&color=FFC93C&style=flat-square&label=Profile+views" alt="Contador de visualizações do perfil" />

<details>
<summary>Psst — tem algo escondido aqui. Abre.</summary>

<br/>

Você achou o easter egg. 🧹

A bruxinha voando embaixo do banner não é decoração — é o lembrete de que engenharia séria e encanto não são opostos. Race conditions eliminadas, autorização no servidor, testes que conseguem falhar... e uma bruxa cruzando o céu enquanto tudo se sustenta.

Se você é recrutador lendo isto: o rigor é real, e o cuidado com a pessoa do outro lado da tela também. Essa combinação é o ponto inteiro.

</details>

## Gráfico de contribuições

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake.svg" />
  <img alt="Snake eating my contributions" src="https://raw.githubusercontent.com/cauanicordeiro/cauanicordeiro/output/github-contribution-grid-snake.svg" />
</picture>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=cauanicordeiro&theme=dark&hide_border=true&background=141A10&ring=FFC93C&fire=FFC93C&currStreakLabel=A8C686" alt="GitHub streak" />


