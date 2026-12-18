# Astrea (Aurum)

### Astrea (Aurum) for Claude, Cursor and AI agents

> ⚠️ MCP.AI is not affiliated with, sponsored or endorsed by Aurum or Astrea. Astrea is a trademark of its owner and is mentioned only to indicate which software this MCP works with. You connect your own firm's account.

Connect **Astrea (Aurum)**, legal-practice software, to your AI agent. Look up cases, clients, the calendar (hearings, meetings, deadlines and tasks), case timelines, tags and finances (fees and expenses) — and keep the firm organized too: register clients, open cases, set deadlines, hearings and tasks, generate documents from your own templates, tag in bulk and close cases. The AI also reads your team's comments on tasks, deadlines, hearings and timeline entries and downloads their attachments. Changes only happen when you ask.

- 📊 **47 tools**, for reading and writing
- ✏️ **Read and write** — the AI looks things up and also creates and updates clients, cases, deadlines, hearings, tasks and documents. Only when you ask
- 🗓️ **Deadlines, hearings and tasks** attached to the case, with the due date calculated by Astrea itself (business or calendar days)
- 🗂️ **Bulk housekeeping** — tag and close many cases at once
- 📎 **Comments and attachments**: the AI reads the comments on tasks, deadlines, hearings, appointments and timeline entries and downloads the attachments (returns a link to the file)
- 🔑 **Three ways to connect your firm's account**: username and password; no password, by inviting a user in Astrea; or through the Astrea official API (beta, lookups only: cases, timelines and calendar; Aurum must enable the API on your account)
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Astrea (Aurum)` and **URL** `https://api.mcp.ai/p_astrea`.

### Cursor

[➕ Install Astrea (Aurum) in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=astrea&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9hc3RyZWEifQ==)

### VS Code (Copilot Chat)

[➕ Install Astrea (Aurum) in VS Code](vscode:mcp/install?name=astrea&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_astrea%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_astrea
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How many cases does each client have in Astrea?
List the Astrea tags and the cases tagged as success, with their value
Find these 30 cases by their case number and tell me which ones have a hearing in the next 2 weeks
Register the client Maria Souza (CPF and email below) and open a court case for her
Add a 15-business-day deadline to case 0001234-56.2026.8.12.0001 starting today, with drafting and review tasks
Tag every case of client X as Civil and close the ones that have already been decided
Generate a power of attorney for this case with the Procuração PJ template and attach the PDF petition
Which tasks have no due date? Move the overdue ones to the Urgent kanban column
Summarize the outstanding fees per client this month
Summarize the comments on client X's defense task and download the attachment the client sent
What did the team comment on this week's hearings?
```

---

## 47 tools available

| Tool | Description |
|---|---|
| `astrea_conta` | Conta do escritório: plano contratado (Light/Up/Smart/Company/VIP), status e dias de trial restantes. |
| `astrea_processos_buscar` | Acha processos pelo número CNJ (ou trecho) e por texto do título ou cliente; mande vários números de uma vez. |
| `astrea_processos_list` | Lista uma página de processos, com filtros por cliente, etiqueta e situação. |
| `astrea_processos_count` | Total de processos, com os mesmos filtros. |
| `astrea_processos_por_cliente` | Resumo por cliente: quantidade de processos e soma do valor da causa. |
| `astrea_processos_novos_por_mes` | Processos novos por mês, pela data de distribuição. |
| `astrea_clientes` | Lista clientes e contatos, busca por nome ou CPF/CNPJ e abre a ficha completa. |
| `astrea_cliente_criar` | Cadastra cliente PF ou PJ (com representante legal), sem duplicar quem já existe. |
| `astrea_cliente_editar` | Completa ou altera um cliente: só muda o que você enviar. |
| `astrea_agenda_global` | Agenda do escritório numa janela de datas: audiências, reuniões, prazos e tarefas. |
| `astrea_agenda_por_cliente` | A mesma agenda, agrupada por cliente. |
| `astrea_andamentos` | Linha do tempo (andamentos) de um processo; separa captura automática de manual. |
| `astrea_etiquetas` | Lista as etiquetas (tags) do Astrea. |
| `astrea_financeiro_honorarios` | Honorários do processo: total, recebido e em aberto. |
| `astrea_financeiro_despesas` | Despesas do processo. |
| `astrea_etiquetar_aplicar` | Aplica etiquetas em muitos processos de uma vez. |
| `astrea_etiquetar_remover` | Remove etiquetas de muitos processos de uma vez. |
| `astrea_andamento_criar` | Lança um andamento manual na linha do tempo do processo. |
| `astrea_documento_upload` | Anexa documentos (PDF e outros arquivos) a um processo. |
| `astrea_modelos` | Lista os modelos de documento cadastrados no Astrea. |
| `astrea_documento_gerar` | Gera um documento a partir de um modelo do Astrea e vincula ao processo. |
| `astrea_encerrar` | Encerra processos em lote, gravando o valor da condenação se quiser. |
| `astrea_processo_editar` | Edita o objeto e o valor da condenação de um processo. |
| `astrea_processo_criar` | Abre um processo judicial novo (título, cliente, CNJ, tribunal, vara). |
| `astrea_caso_criar` | Abre um caso extrajudicial ou consultivo (consultoria, contrato, licitação), sem CNJ. |
| `astrea_tarefa_criar` | Cria uma tarefa no processo, com prazo, responsável, recorrência e coluna do kanban. |
| `astrea_prazo_criar` | Cria um prazo processual (data fatal pronta ou contada em dias úteis ou corridos pelo Astrea) com as tarefas vinculadas. |
| `astrea_prazo_editar` | Edita um prazo no lugar; ao mudar a data fatal, move as tarefas abertas junto. |
| `astrea_prazo_cancelar` | Cancela um prazo com motivo, mantendo o histórico. |
| `astrea_prazo_excluir` | Exclui um prazo de vez (apaga também as tarefas vinculadas). |
| `astrea_audiencia_criar` | Agenda uma audiência (presencial, virtual ou híbrida) com as tarefas de preparação. |
| `astrea_audiencia_editar` | Reagenda ou corrige uma audiência sem perder as tarefas vinculadas. |
| `astrea_audiencia_excluir` | Exclui uma audiência (apaga também as tarefas vinculadas). |
| `astrea_compromisso_criar` | Agenda um compromisso ou reunião vinculado a um processo, com recorrência opcional. |
| `astrea_responsaveis` | Lista os usuários do escritório, para atribuir responsável a prazos, audiências e tarefas. |
| `astrea_tarefa_editar` | Edita descrição, prazo ou responsável de uma tarefa. |
| `astrea_tarefa_excluir` | Exclui uma tarefa. |
| `astrea_tarefa_etiquetar_aplicar` | Aplica etiquetas em uma ou várias tarefas. |
| `astrea_tarefa_etiquetar_remover` | Remove etiquetas de tarefas. |
| `astrea_compromisso_editar` | Adia, antecipa ou corrige um compromisso. |
| `astrea_kanbans` | Lista os quadros kanban e as colunas de cada um. |
| `astrea_tarefas_listar` | Lista tarefas por processo, por prazo ou sem prazo, com filtros. |
| `astrea_tarefa_comentarios` | Lê os comentários de uma ou várias tarefas, com texto, autor, data e anexos. |
| `astrea_evento_comentarios` | Lê os comentários de um prazo, audiência, compromisso ou andamento. |
| `astrea_anexo_baixar` | Baixa um anexo de comentário (PDF, documento, imagem) e devolve o link temporário do arquivo, até 25 MB. |
| `astrea_tarefa_mover` | Move tarefas para outra coluna do kanban. |
| `astrea_compromisso_excluir` | Exclui (cancela) um compromisso. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)


---

## What you can do

- **Cases** — find by case number (several at once), list, count, summary per client and new per month; open a court case or an advisory case; edit the subject and the awarded amount; close in bulk.
- **Clients** — search by name or CPF/CNPJ, open the full record, register individuals and companies (with legal representative) without creating duplicates, and complete unfinished records.
- **Calendar** — hearings, meetings, deadlines and tasks, firm-wide or per client, within a date range.
- **Deadlines** — create a procedural deadline with a ready due date or counted in business or calendar days from the notice, with linked tasks; edit (moving open tasks along), cancel with a reason or delete.
- **Hearings and appointments** — schedule, reschedule, fix and cancel, with preparation tasks and a responsible person per activity.
- **Tasks and kanban** — create (with due date, recurrence and column), edit, tag, move across columns and list, including the ones without a due date.
- **Timeline and documents** — read the case timeline, post a manual entry, generate a document from your Astrea templates and attach files to the case.
- **Comments and attachments** — read the comments on tasks, deadlines, hearings, appointments and timeline entries (text, author and date) and download their attachments: the response carries a temporary link to the file, up to 25 MB.
- **Tags** — list and apply or remove in bulk, on cases and tasks, to classify and organize the portfolio.
- **Finance** — fees (total, received and open) and expenses per case, to build client reports and track success fees.

## How to connect

1. Add this server's URL to your AI client and sign in to MCP.AI.
2. Connect your firm's account in one of three ways:
   - **Username and password** of an Astrea user (recommended; ideally a user dedicated to the integration, since Astrea keeps one active session per user). Gives access to every tool.
   - **Inviting a user** in Astrea, without sharing a password. The invited user takes one seat of your plan.
   - **Astrea official API** (beta): generate the Client ID and Client Secret in Astrea, under Integrações > API, and authorize in Astrea itself. It only looks up cases, timelines and calendar, and Aurum must enable the API on your account. For writes, clients, tags and finance, use username and password.
3. Ask in natural language. Read tools work with any access profile; write tools depend on the profile of the connected user.

---

## Pricing

Plans start at a free tier. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Can the AI change data in my Astrea?**
Yes, and only when you ask: create and update clients, cases, deadlines, hearings, appointments, tasks, tags and documents, and close cases. Deletions and cancellations ask for confirmation first. If you only want read access, tell the agent so, or connect a user whose access profile does not allow edits.

**How do I connect my account?**
Three ways: the username and password of a user of your firm in Astrea (recommended, with a user dedicated to the integration); inviting a user in Astrea without sharing a password (the invited user takes one seat of your plan); or the Astrea official API, in beta, which only reads cases, timelines and calendar and must be enabled on your account by Aurum. Once connected, just ask.

**Is the calculated due date reliable?**
The count is done by Astrea itself (business or calendar days, with the holidays and the court recess in its calendar) and the response shows the date and what was considered. Confirm the date with the court before relying on it — which is what Astrea itself recommends.

**Which plan do I need?**
The MCP plan follows your firm's Astrea plan (Up, Smart, Company or VIP). To try it, you get 10 free calls in 24 hours, no card required.

**Is MCP.AI affiliated with Astrea?**
No. MCP.AI is not affiliated with, sponsored or endorsed by Aurum or Astrea. Astrea is a trademark of its owner and is mentioned only to indicate which software this MCP works with. You connect your own firm's account.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes — any client that speaks MCP over HTTP, or the REST API with your workspace key. See the skill in this repository.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [astrea@mcp.ai](mailto:astrea@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/astrea-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_astrea` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
