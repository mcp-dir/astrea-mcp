# Astrea (Aurum)

### Astrea (Aurum) para Claude, Cursor e agentes de IA

> ⚠️ A MCP.AI não é afiliada, patrocinada nem endossada pela Aurum nem pelo Astrea. Astrea é marca de seu titular, citada apenas para indicar com qual software este MCP funciona. Você conecta a conta do seu próprio escritório.

Conecte o **Astrea (Aurum)**, software jurídico, ao seu agente de IA. Consulte processos, clientes, agenda (audiências, reuniões, prazos e tarefas), andamentos, etiquetas e financeiro (honorários e despesas) — e também organize o escritório: cadastre clientes PF e PJ, abra processos e casos, lance prazos, audiências e tarefas, gere documentos a partir dos seus modelos, etiquete em lote e encerre processos. A IA também lê os comentários da equipe em tarefas, prazos, audiências e andamentos e baixa os anexos. As alterações só acontecem quando você pede.

- 📊 **47 ferramentas**, de consulta e de escrita
- ✏️ **Lê e escreve** — a IA consulta e também cria e altera clientes, processos, prazos, audiências, tarefas e documentos. Só quando você pede
- 🗓️ **Prazos, audiências e tarefas** vinculados ao processo, com a data fatal calculada pelo próprio Astrea (dias úteis ou corridos)
- 🗂️ **Organização em lote** — etiquetar e encerrar muitos processos de uma vez
- 📎 **Comentários e anexos**: a IA lê os comentários de tarefas, prazos, audiências, compromissos e andamentos e baixa os anexos (devolve o link do arquivo)
- 🔑 **Três jeitos de conectar a conta do escritório**: usuário e senha; sem senha, convidando um usuário no Astrea; ou pela API oficial do Astrea (beta, só consulta de processos, andamentos e agenda; a conta precisa ter a API liberada pela Aurum)
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Astrea (Aurum)` e **URL** `https://api.mcp.ai/p_astrea`.

### Cursor

[➕ Instalar Astrea (Aurum) no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=astrea&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9hc3RyZWEifQ==)

### VS Code (Copilot Chat)

[➕ Instalar Astrea (Aurum) no VS Code](vscode:mcp/install?name=astrea&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_astrea%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_astrea
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quantos processos cada cliente tem comigo no Astrea?
Liste as etiquetas do Astrea e os processos da etiqueta de êxito, com o valor
Ache estes 30 processos pelo número CNJ e diga quais têm audiência nas próximas 2 semanas
Cadastra a cliente Maria Souza (CPF e e-mail a seguir) e abre um processo judicial para ela
Lança no processo 0001234-56.2026.8.12.0001 um prazo de 15 dias úteis a partir de hoje, com tarefas de minuta e revisão
Marca como Cível todos os processos do cliente X e encerra os que já foram julgados
Gera uma procuração para esse processo com o modelo Procuração PJ e anexa a petição em PDF
Quais tarefas estão sem prazo no escritório? Coloca as atrasadas na coluna Urgência do kanban
Resume os honorários em aberto de cada cliente neste mês
Resume os comentários da tarefa de contestação do cliente X e baixa o anexo que o cliente mandou
O que a equipe comentou nas audiências desta semana?
```

---

## 47 ferramentas disponíveis

| Tool | Descrição |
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

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)


---

## O que dá pra fazer

- **Processos e casos** — achar pelo número CNJ (vários de uma vez), listar, contar, resumo por cliente e novos por mês; abrir processo judicial ou caso extrajudicial; ajustar objeto e valor da condenação; encerrar em lote.
- **Clientes** — buscar por nome ou CPF/CNPJ, abrir a ficha completa, cadastrar PF e PJ (com representante legal) sem duplicar quem já existe, e completar cadastros incompletos.
- **Agenda** — audiências, reuniões, prazos e tarefas do escritório, tudo junto ou por cliente, numa janela de datas.
- **Prazos** — lançar prazo processual com a data fatal pronta ou contada em dias úteis ou corridos a partir da intimação, já com as tarefas vinculadas; editar (movendo as tarefas junto), cancelar com motivo ou excluir.
- **Audiências e compromissos** — agendar, reagendar, corrigir e cancelar, com tarefas de preparação e responsável por atividade.
- **Tarefas e kanban** — criar (com prazo, recorrência e coluna), editar, etiquetar, mover de coluna e listar, inclusive as que estão sem prazo.
- **Andamentos e documentos** — ler a linha do tempo do processo, lançar andamento manual, gerar documento a partir dos modelos do Astrea e anexar arquivos ao processo.
- **Comentários e anexos** — ler os comentários de tarefas, prazos, audiências, compromissos e andamentos (texto, autor e data) e baixar os anexos deles: a resposta traz um link temporário do arquivo, até 25 MB.
- **Etiquetas** — listar e aplicar ou remover em lote, em processos e em tarefas, para classificar e organizar a carteira.
- **Financeiro** — honorários (total, recebido e em aberto) e despesas por processo, para montar o relatório ao cliente e acompanhar o êxito.

## Como conectar

1. Adicione a URL deste repo no seu cliente de IA e faça login na MCP.AI.
2. Conecte a conta do seu escritório, de um destes três jeitos:
   - **Usuário e senha** de um usuário do Astrea (recomendado; de preferência um usuário dedicado só para a integração, porque o Astrea mantém uma sessão ativa por usuário). Dá acesso a todas as ferramentas.
   - **Convidando um usuário** pelo Astrea, sem passar senha. O usuário convidado ocupa uma vaga do plano.
   - **API oficial do Astrea** (beta): você gera o Client ID e o Client Secret no Astrea, em Integrações > API, e autoriza no próprio Astrea. Só consulta processos, andamentos e agenda, e a conta precisa ter a API liberada pela Aurum. Para escrever, clientes, etiquetas e financeiro, use usuário e senha.
3. Peça em linguagem natural. As ferramentas de consulta funcionam em qualquer perfil de acesso; as de escrita dependem do perfil do usuário conectado.

---

## Preços

Planos a partir do tier grátis. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**A IA pode alterar dados no meu Astrea?**
Pode, e só quando você pede: criar e editar clientes, processos e casos, prazos, audiências, compromissos, tarefas, etiquetas e documentos, e encerrar processos. Exclusões e cancelamentos pedem confirmação antes. Se quiser só consultas, peça isso ao agente ou conecte um usuário cujo perfil de acesso não permita edição.

**Como conecto minha conta?**
De três jeitos: com o usuário e a senha de um usuário do Astrea do seu escritório (recomendado, com um usuário dedicado à integração); convidando um usuário no Astrea, sem passar senha (o usuário convidado ocupa uma vaga do seu plano); ou pela API oficial do Astrea, em beta, que só consulta processos, andamentos e agenda e precisa estar liberada na sua conta pela Aurum. Depois de conectar, é só pedir.

**A data fatal calculada está certa?**
A contagem é feita pelo próprio Astrea (dias úteis ou corridos, com os feriados e o recesso do calendário dele) e a resposta mostra a data e o que foi considerado. Confirme a data no tribunal antes de contar com ela — é o que o próprio Astrea recomenda.

**Preciso de qual plano?**
O plano do MCP acompanha o plano do seu escritório no Astrea (Up, Smart, Company ou VIP). Para conhecer, são 10 chamadas grátis em 24 horas, sem cartão.

**A MCP.AI é afiliada ao Astrea?**
Não. A MCP.AI não é afiliada, patrocinada nem endossada pela Aurum nem pelo Astrea. Astrea é marca de seu titular, citada apenas para indicar com qual software este MCP funciona. Você conecta a conta do seu próprio escritório.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP, ou a REST API com a chave do seu workspace. Veja a skill deste repositório.

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.


---

## Suporte

- 📧 [astrea@mcp.ai](mailto:astrea@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/astrea-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_astrea` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
