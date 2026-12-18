---
name: astrea-mcp
description: Skill da REST API do Astrea (Aurum) na MCP.AI: 47 endpoints em /api/astrea. Conecte o **Astrea (Aurum)**, software jurídico, ao seu agente de IA. Consulte processos, clientes, agenda (audiências, reuniões, prazos e tarefas), andamentos, etiquetas e financeiro (honorários e despesas) — e também organize o escritório: cadastre clientes PF e PJ, abra processos e casos, lance prazos, audiências e tarefas, gere documentos a partir dos seus modelos, etiquete em lote e encerre processos. A IA também lê os comentários da equipe em tarefas, prazos, audiências e andamentos e baixa os anexos. As alterações só acontecem quando você pede. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Astrea (Aurum) — REST API skill

Você tem acesso à **Astrea (Aurum)** REST API na MCP.AI.

> Conecte o **Astrea (Aurum)**, software jurídico, ao seu agente de IA. Consulte processos, clientes, agenda (audiências, reuniões, prazos e tarefas), andamentos, etiquetas e financeiro (honorários e despesas) — e também organize o escritório: cadastre clientes PF e PJ, abra processos e casos, lance prazos, audiências e tarefas, gere documentos a partir dos seus modelos, etiquete em lote e encerre processos. A IA também lê os comentários da equipe em tarefas, prazos, audiências e andamentos e baixa os anexos. As alterações só acontecem quando você pede.

## Base URL

```
https://api.mcp.ai/api/astrea
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/astrea/agenda/global \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"date_from":"...","date_to":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/astrea/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (47)

#### `astrea_agenda_global`

Agenda do escritório no Astrea — audiências (HEARING), reuniões/eventos (EVENT), prazos (DEADLINE) e tarefas (TASK). _(POST /api/astrea/agenda/global)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `date_from` | string | Sim | Início da janela, AAAA-MM-DD (ex.: 2026-01-01) |
| `date_to` | string | Sim | Fim da janela, AAAA-MM-DD (ex.: 2026-12-31) |

#### `astrea_agenda_por_cliente`

Agenda do escritório no Astrea — audiências (HEARING), reuniões/eventos (EVENT), prazos (DEADLINE) e tarefas (TASK). _(POST /api/astrea/agenda/por/cliente)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `date_from` | string | Sim | Início da janela, AAAA-MM-DD (ex.: 2026-01-01) |
| `date_to` | string | Sim | Fim da janela, AAAA-MM-DD (ex.: 2026-12-31) |

#### `astrea_andamento_criar`

Lança um andamento (histórico) MANUAL num processo do Astrea — registra um ato/observação na timeline do processo (não é captura automática do tribunal). _(POST /api/astrea/andamento/criar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo (ver astrea_processos) |
| `description` | string | Sim | texto do andamento (aceita HTML simples) |
| `date` | string | Não | data/hora ISO (ex.: 2026-06-30); omita para agora |
| `responsible_id` | string | Não | id de quem praticou o ato (ver astrea_responsaveis); omita para o usuário da integração |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |
| `responsible_ids` | string[] | Não | Bulk mode: multiple values for responsible_id |

#### `astrea_andamentos`

Andamentos (timeline/histórico) de um processo no Astrea — base para gerar relatórios ao cliente. _(POST /api/astrea/andamentos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo (ver astrea_processos) |
| `only_manual` | boolean | Não | true = só andamentos manuais (exclui AUTOMATIC_*) |
| `limit` | integer | Não | máximo de andamentos |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |

#### `astrea_anexo_baixar`

Baixa um ANEXO de comentário do Astrea (PDF, documento, imagem…) e devolve em files[] com download_url e file_id; arquivo de texto pode ser lido com arquivo_ler. _(POST /api/astrea/anexo/baixar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `anexo_ref` | string | Sim | anexo_ref do anexo (de astrea_tarefa_comentarios / astrea_evento_comentarios) |
| `nome` | string | Não | nome do arquivo (campo nome do anexo) |

#### `astrea_audiencia_criar`

Cria uma AUDIÊNCIA no Astrea (aparece como audiência na agenda, no filtro e nos relatórios de audiências), vinculada a um processo ou caso, e opcionalmente as TAREFAS de preparação dela, tudo numa cha _(POST /api/astrea/audiencia/criar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo ou caso (ver astrea_processos) |
| `title` | string | Sim | título da audiência, com o tipo (ex.: "Audiência de conciliação") |
| `start` | string | Sim | início, data e hora do fórum (ex.: 2026-11-10T14:00:00) |
| `end` | string | Não | fim no mesmo dia (ex.: 2026-11-10T15:00:00); omita para 30 min após o início |
| `modalidade` | string | Não | modalidade: "presencial", "virtual", "hibrida" ou "nao_se_aplica" (presencial, virtual, hibrida, nao_se_aplica) |
| `location` | string | Não | endereço (presencial) ou link da sala virtual |
| `forum` | string | Não | fórum |
| `sala` | string | Não | sala do fórum |
| `responsible_id` | string | Não | id do responsável pela audiência (ver astrea_responsaveis); omita para o usuário da integração |
| `comments` | string | Não | observações da audiência |
| `tarefas` | object[] | Não | tarefas vinculadas à audiência (até 20) |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |
| `responsible_ids` | string[] | Não | Bulk mode: multiple values for responsible_id |

#### `astrea_audiencia_editar`

Edita uma AUDIÊNCIA do Astrea no lugar, PRESERVANDO o hearing_id (redesignar data/hora, mudar modalidade, local/link, fórum, sala, responsável, título ou observações). _(POST /api/astrea/audiencia/editar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `hearing_id` | string | Sim | id da audiência (de astrea_audiencia_criar) |
| `title` | string | Não | novo título |
| `start` | string | Não | novo início (ex.: 2026-11-10T14:00:00); sem end, a duração é preservada |
| `end` | string | Não | novo fim, mesmo dia do início |
| `modalidade` | string | Não | nova modalidade (presencial, virtual, hibrida, nao_se_aplica) |
| `location` | string | Não | novo endereço ou link da sala (string vazia remove) |
| `forum` | string | Não | novo fórum |
| `sala` | string | Não | nova sala do fórum |
| `comments` | string | Não | novas observações |
| `responsible_id` | string | Não | novo responsável (ver astrea_responsaveis) |
| `hearing_ids` | string[] | Não | Bulk mode: multiple values for hearing_id |
| `responsible_ids` | string[] | Não | Bulk mode: multiple values for responsible_id |

#### `astrea_audiencia_excluir`

Exclui uma AUDIÊNCIA do Astrea. _(POST /api/astrea/audiencia/excluir)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `hearing_id` | string | Sim | id da audiência (de astrea_audiencia_criar) |
| `hearing_ids` | string[] | Não | Bulk mode: multiple values for hearing_id |

#### `astrea_caso_criar`

Cria um CASO extrajudicial/consultivo novo no Astrea. _(POST /api/astrea/caso/criar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `titulo` | string | Sim | título/descrição do caso (obrigatório) |
| `customer_id` | string | Não | id do cliente/contato existente (ver astrea_clientes) |
| `customer_nome` | string | Não | nome do cliente a criar, se não existir (criado ao salvar) |
| `qualificacao` | string | Não | qualificação do cliente (padrão "Cliente") |
| `polo` | string | Não | polo: Ativo, Passivo ou Neutro (padrão Ativo) |
| `responsavel_id` | string | Não | id do responsável (ver astrea_responsaveis); padrão = usuário da integração |
| `objeto` | string | Não | descrição/objeto do caso |
| `valor_envolvido` | number | Não | valor envolvido |
| `data_abertura` | string | Não | data de abertura, AAAA-MM-DD |
| `tag_ids` | string[] | Não | ids de etiquetas (ver astrea_etiquetas) |

#### `astrea_cliente_criar`

Cadastra um cliente (pessoa física ou jurídica) no Astrea, com os dados completos. _(POST /api/astrea/cliente/criar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `tipo` | string | Sim | "PF" pessoa física ou "PJ" pessoa jurídica (PF, PJ) |
| `nome` | string | Sim | nome completo (PF) ou razão social (PJ) |
| `cpf_cnpj` | string | Não | CPF (PF) ou CNPJ (PJ), com ou sem pontuação |
| `nome_fantasia` | string | Não | PJ: nome fantasia. PF: apelido |
| `rg_ie` | string | Não | PF: RG. PJ: inscrição estadual |
| `telefones` | object[] | Não | telefones |
| `emails` | object[] | Não | e-mails |
| `endereco` | object | Não | endereço principal |
| `etiquetas` | string[] | Não | etiquetas: ids ou nomes (ver astrea_etiquetas) |
| `observacoes` | string | Não | observações (campo Comentários da ficha) |
| `classificacao` | string | Não | "cliente" (padrão) ou "contato" (cliente, contato) |
| `representante` | object | Não | PJ: representante legal/contato da empresa (campo Rep. Legal). cliente_id OU nome |
| `permitir_duplicado` | boolean | Não | true cria mesmo se já houver cliente com o mesmo CPF/CNPJ/nome (raro) |

#### `astrea_cliente_editar`

Completa ou altera um cliente existente no Astrea (ex.: o cliente criado só com o nome ao abrir um caso). _(POST /api/astrea/cliente/editar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `cliente_id` | string | Sim | id do cliente (ver astrea_clientes) |
| `nome` | string | Não | novo nome/razão social |
| `cpf_cnpj` | string | Não | CPF/CNPJ, com ou sem pontuação |
| `nome_fantasia` | string | Não | PJ: nome fantasia. PF: apelido |
| `rg_ie` | string | Não | PF: RG. PJ: inscrição estadual |
| `telefones` | object[] | Não | telefones a acrescentar |
| `remover_telefones` | string[] | Não | números a remover |
| `emails` | object[] | Não | e-mails a acrescentar |
| `remover_emails` | string[] | Não | e-mails a remover |
| `endereco` | object | Não | campos a alterar no endereço principal |
| `endereco_novo` | object | Não | endereço adicional |
| `etiquetas` | string[] | Não | etiquetas a acrescentar (ids ou nomes) |
| `remover_etiquetas` | string[] | Não | etiquetas a remover (ids ou nomes) |
| `observacoes` | string | Não | observações (substitui o texto atual) |
| `classificacao` | string | Não | "cliente" ou "contato" (cliente, contato) |
| `representante` | object | Não | PJ: representante legal/contato da empresa (campo Rep. Legal). cliente_id OU nome |
| `remover_representante` | boolean | Não | true tira o representante legal da PJ |
| `permitir_duplicado` | boolean | Não | true aceita CPF/CNPJ que já está em outro cliente (raro) |
| `cliente_ids` | string[] | Não | Bulk mode: multiple values for cliente_id |

#### `astrea_clientes`

Clientes/contatos do escritório no Astrea. _(POST /api/astrea/clientes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `busca` | string | Não | nome (ou trecho) ou CPF/CNPJ do cliente, com ou sem pontuação |
| `cliente_id` | string | Não | id do cliente para ver a ficha completa |
| `limit` | integer | Não | Itens por página |
| `cursor` | string | Não | Cursor da página anterior (paginação); omita na 1ª página |
| `cliente_ids` | string[] | Não | Bulk mode: multiple values for cliente_id |

#### `astrea_compromisso_criar`

Cria um COMPROMISSO/evento na agenda, vinculado a um processo no Astrea. _(POST /api/astrea/compromisso/criar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo (ver astrea_processos) |
| `title` | string | Sim | título do compromisso |
| `start` | string | Sim | início em ISO (ex.: 2026-07-10T14:00:00Z) |
| `end` | string | Não | fim em ISO; omita para 30 min após o início |
| `all_day` | boolean | Não | true = dia inteiro |
| `location` | string | Não | endereço/local do compromisso |
| `responsible_id` | string | Não | id do responsável (ver astrea_responsaveis); omita para o usuário da integração |
| `repeat` | object | Não | recorrência: cria a SÉRIE inteira numa só chamada (cada ocorrência é uma tarefa/compromisso independente, editável/excluível individualmente). Omita para um único item. |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |
| `responsible_ids` | string[] | Não | Bulk mode: multiple values for responsible_id |

#### `astrea_compromisso_editar`

Edita um COMPROMISSO/evento da agenda do Astrea (altera no lugar, PRESERVANDO o appointment_id). _(POST /api/astrea/compromisso/editar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `appointment_id` | string | Sim | id do compromisso (de astrea_compromisso_criar) |
| `title` | string | Não | novo título do compromisso |
| `start` | string | Não | novo início em ISO (ex.: 2026-07-10T14:00:00Z); sem end, a duração é preservada |
| `end` | string | Não | novo fim em ISO |
| `all_day` | boolean | Não | true = dia inteiro |
| `location` | string | Não | novo endereço/local (string vazia remove) |
| `responsible_id` | string | Não | novo responsável (ver astrea_responsaveis) |
| `appointment_ids` | string[] | Não | Bulk mode: multiple values for appointment_id |
| `responsible_ids` | string[] | Não | Bulk mode: multiple values for responsible_id |

#### `astrea_compromisso_excluir`

Exclui um COMPROMISSO/evento da agenda do Astrea. _(POST /api/astrea/compromisso/excluir)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `appointment_id` | string | Sim | id do compromisso (de astrea_compromisso_criar) |
| `appointment_ids` | string[] | Não | Bulk mode: multiple values for appointment_id |

#### `astrea_conta`

Conta do escritório no Astrea: plano contratado (Light/Up/Smart/Company/VIP), status (trial/ativo), dias de trial restantes, tenant e perfil. _(POST /api/astrea/conta)_

#### `astrea_documento_gerar`

Gera um documento a partir de um MODELO cadastrado no Astrea e o vincula ao processo (área Documentos). _(POST /api/astrea/documento/gerar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `model` | string | Sim | id ou nome do modelo (ver astrea_modelos), ex.: "Procuração PJ" |
| `case_id` | string | Sim | id do processo (ver astrea_processos) |
| `title` | string | Não | título do documento gerado; se omitir, usa o nome do modelo |
| `responsible_id` | string | Não | id do responsável (ver astrea_responsaveis); omita para o usuário da integração |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |
| `responsible_ids` | string[] | Não | Bulk mode: multiple values for responsible_id |

#### `astrea_documento_upload`

Anexa um DOCUMENTO a um processo do Astrea (PDF de petição, comprovante, certidão, decisão, etc.). _(POST /api/astrea/documento/upload)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo (ver astrea_processos) |
| `attachments` | object[] | Sim | arquivos a anexar (UMA forma por arquivo: file_url, upload_id ou file_base64; sem nenhuma, a tool devolve o comando de upload) |
| `description` | string | Não | descrição do documento; se omitir, usa o nome dos arquivos |
| `responsible_id` | string | Não | id do responsável (ver astrea_responsaveis); omita para o usuário da integração |
| `permitir_duplicado` | boolean | Não | true só se o usuário pediu explicitamente outra cópia dos mesmos arquivos no mesmo processo |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |
| `responsible_ids` | string[] | Não | Bulk mode: multiple values for responsible_id |

#### `astrea_encerrar`

Encerra (inativa) processos no Astrea, EM LOTE — marca a situação como encerrado (as informações continuam disponíveis para consulta). _(POST /api/astrea/encerrar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_ids` | string[] | Sim | ids dos processos a encerrar (ver astrea_processos). Até 500 por chamada. |
| `conviction_amount` | number | Não | opcional: valor da condenação a gravar no encerramento |
| `unlink_from_court` | boolean | Não | opcional: true também desvincula do tribunal (para de receber andamentos automáticos) |

#### `astrea_etiquetar_aplicar`

Aplica ou remove etiquetas (tags) em PROCESSOS do Astrea, EM LOTE — use para classificar/higienizar a carteira (ex.: marcar a área de centenas de processos de uma vez). _(POST /api/astrea/etiquetar/aplicar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_ids` | string[] | Sim | ids dos processos (ver astrea_processos). Até 500 por chamada. |
| `tag_ids` | string[] | Sim | ids das etiquetas a aplicar/remover (ver astrea_etiquetas). |

#### `astrea_etiquetar_remover`

Aplica ou remove etiquetas (tags) em PROCESSOS do Astrea, EM LOTE — use para classificar/higienizar a carteira (ex.: marcar a área de centenas de processos de uma vez). _(POST /api/astrea/etiquetar/remover)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_ids` | string[] | Sim | ids dos processos (ver astrea_processos). Até 500 por chamada. |
| `tag_ids` | string[] | Sim | ids das etiquetas a aplicar/remover (ver astrea_etiquetas). |

#### `astrea_etiquetas`

Lista as etiquetas (tags) do Astrea — id, label, cor, restrictions (CASES/TASKS/APPOINTMENTS). _(POST /api/astrea/etiquetas)_

#### `astrea_evento_comentarios`

Lê os COMENTÁRIOS de um prazo, audiência, compromisso ou andamento do Astrea: texto completo, autor, data e anexos de cada comentário. _(POST /api/astrea/evento/comentarios)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `tipo` | string | Sim | tipo do item comentado (prazo, audiencia, compromisso, andamento) |
| `id` | string | Sim | id do prazo, audiência, compromisso ou andamento |
| `incluir_automaticos` | boolean | Não | true = inclui registros automáticos do Astrea |
| `limite` | integer | Não | quantos comentários, dos mais recentes |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `astrea_financeiro_despesas`

Resumo financeiro de um processo no Astrea. _(POST /api/astrea/financeiro/despesas)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |

#### `astrea_financeiro_honorarios`

Resumo financeiro de um processo no Astrea. _(POST /api/astrea/financeiro/honorarios)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |

#### `astrea_kanbans`

Lista os quadros KANBAN de tarefas do escritório no Astrea, com as colunas de cada um (id, nome, tipo: BACKLOG = entrada, DONE = concluído). _(POST /api/astrea/kanbans)_

#### `astrea_modelos`

Lista os MODELOS de documento cadastrados no Astrea (procuração, contrato de honorários, petição, etc.). _(POST /api/astrea/modelos)_

#### `astrea_prazo_cancelar`

CANCELA um PRAZO processual no Astrea com MOTIVO (ex.: a controladoria cancela o prazo de uma apelação porque cabem embargos de declaração). _(POST /api/astrea/prazo/cancelar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `prazo_id` | string | Sim | id do prazo (de astrea_prazo_criar ou de um DEADLINE em astrea_agenda) |
| `motivo` | string | Sim | motivo do cancelamento (ex.: "recurso incabível, cabem embargos de declaração") |
| `prazo_ids` | string[] | Não | Bulk mode: multiple values for prazo_id |

#### `astrea_prazo_criar`

Cria um PRAZO processual no Astrea (aparece como prazo na agenda e nos relatórios de prazos, não como tarefa solta), vinculado a um processo ou caso, e opcionalmente as TAREFAS que dependem dele, tudo _(POST /api/astrea/prazo/criar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo ou caso (ver astrea_processos) |
| `title` | string | Sim | título do prazo (ex.: "Protocolar exceção de pré-executividade") |
| `due_date` | string | Não | data fatal pronta, AAAA-MM-DD (ex.: 2026-11-06). Ou use dias + data_inicial |
| `dias` | integer | Não | quantidade de dias do prazo para o Astrea calcular a data fatal (ex.: 15). Exige data_inicial; não combine com due_date |
| `contagem` | string | Não | como contar os dias: "uteis" (padrão, o Astrea pula fim de semana, feriado e recesso) ou "corridos" (uteis, corridos) |
| `data_inicial` | string | Não | data da intimação/publicação de onde a contagem parte, AAAA-MM-DD (só com dias) |
| `considerar_recesso` | boolean | Não | dias úteis: considerar o recesso forense cadastrado no Astrea (padrão true) |
| `responsible_id` | string | Não | id do responsável pelo prazo (ver astrea_responsaveis); omita para o usuário da integração |
| `comments` | string | Não | observações do prazo |
| `tag_ids` | string[] | Não | ids de etiquetas (ver astrea_etiquetas) |
| `tarefas` | object[] | Não | tarefas vinculadas ao prazo (até 20) |

#### `astrea_prazo_editar`

Edita um PRAZO processual do Astrea no lugar, PRESERVANDO o prazo_id (mudar data fatal, título, responsável, observações ou etiquetas). _(POST /api/astrea/prazo/editar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `prazo_id` | string | Sim | id do prazo (de astrea_prazo_criar ou de um DEADLINE em astrea_agenda) |
| `title` | string | Não | novo título |
| `due_date` | string | Não | nova data fatal pronta, AAAA-MM-DD. Ou use dias + data_inicial |
| `dias` | integer | Não | quantidade de dias para o Astrea recalcular a data fatal (exige data_inicial) |
| `contagem` | string | Não | "uteis" (padrão) ou "corridos" (só com dias) (uteis, corridos) |
| `data_inicial` | string | Não | data da intimação/publicação de onde a contagem parte, AAAA-MM-DD (só com dias) |
| `considerar_recesso` | boolean | Não | dias úteis: considerar o recesso forense cadastrado no Astrea (padrão true) |
| `mover_tarefas` | boolean | Não | ao mudar a data fatal, mover junto as tarefas abertas do prazo (padrão true) |
| `comments` | string | Não | novas observações |
| `responsible_id` | string | Não | novo responsável (ver astrea_responsaveis) |
| `tag_ids` | string[] | Não | nova lista de etiquetas do prazo (substitui a atual) |

#### `astrea_prazo_excluir`

EXCLUI um PRAZO processual do Astrea de vez (ex.: prazo lançado em duplicidade ou por engano). _(POST /api/astrea/prazo/excluir)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `prazo_id` | string | Sim | id do prazo (de astrea_prazo_criar ou de um DEADLINE em astrea_agenda) |
| `prazo_ids` | string[] | Não | Bulk mode: multiple values for prazo_id |

#### `astrea_processo_criar`

Cria um PROCESSO judicial novo no Astrea (fecha a paridade CRUD com astrea_processo_editar/astrea_encerrar). _(POST /api/astrea/processo/criar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `titulo` | string | Sim | título do processo (obrigatório) |
| `customer_id` | string | Não | id do cliente/contato existente (ver astrea_clientes) |
| `customer_nome` | string | Não | nome do cliente a criar, se não existir (criado ao salvar) |
| `qualificacao` | string | Não | qualificação da parte cliente, ex.: "Autor", "Requerente", "Exequente" (padrão Autor) |
| `polo` | string | Não | polo da parte cliente: Ativo, Passivo ou Neutro (padrão Ativo) |
| `responsavel_id` | string | Não | id do responsável (ver astrea_responsaveis); padrão = usuário da integração |
| `objeto` | string | Não | descrição/objeto do processo |
| `valor_causa` | number | Não | valor da causa |
| `valor_condenacao` | number | Não | valor da condenação |
| `numero_cnj` | string | Não | número CNJ do processo |
| `tribunal` | string | Não | tribunal/foro, por nome |
| `vara` | string | Não | vara/divisão, por nome |
| `tipo_acao` | string | Não | tipo de ação, por nome |
| `data_distribuicao` | string | Não | data de distribuição, AAAA-MM-DD |
| `instancia` | number | Não | número da instância (padrão 1) |
| `tag_ids` | string[] | Não | ids de etiquetas (ver astrea_etiquetas) |

#### `astrea_processo_editar`

Edita campos de UM processo no Astrea. _(POST /api/astrea/processo/editar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo (ver astrea_processos) |
| `objeto` | string | Não | novo texto do campo "Objeto" (descrição do processo) |
| `conviction_amount` | number | Não | novo valor da condenação |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |

#### `astrea_processos_buscar`

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. _(POST /api/astrea/processos/buscar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `numeros` | string[] | Não | buscar: números CNJ a localizar (ex.: ["0000020-12.2023.5.23.0101"]). Aceita o número parcial (mínimo 4 dígitos); a máscara é ignorada (compara só dígitos). Mande a lista TODA de uma vez — é uma varredura só. |
| `texto` | string | Não | buscar: trecho do título do processo ou do nome do cliente (sem acento/maiúscula importa) |
| `contact_id` | string | Não | list/count: filtrar pelos processos de um cliente (id do contato) |
| `tag_id` | string | Não | list/count: filtrar por etiqueta (id; ver astrea_etiquetas) |
| `status` | string | Não | Situação do processo. "Active"=em andamento (acervo ativo). "Inactive"=encerrados/baixados/arquivados (use este para o acervo encerrado). "Archived"=arquivados manualmente (raro). "All"=todos (ativos + encerrados). Omitido: "Active" em list/count/por_cliente/novos_por_mes; "All" em buscar (achar o processo vale mais que filtrar situação). (Active, Inactive, Archived, All) |
| `limit` | integer | Não | list: itens por página. buscar: teto de resultados do `texto` |
| `cursor` | string | Não | list: cursor da página anterior (paginação); omita na 1ª página |
| `top_n` | integer | Não | por_cliente: limita aos N clientes com mais processos |
| `contact_ids` | string[] | Não | Bulk mode: multiple values for contact_id |
| `tag_ids` | string[] | Não | Bulk mode: multiple values for tag_id |

#### `astrea_processos_count`

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. _(POST /api/astrea/processos/count)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `numeros` | string[] | Não | buscar: números CNJ a localizar (ex.: ["0000020-12.2023.5.23.0101"]). Aceita o número parcial (mínimo 4 dígitos); a máscara é ignorada (compara só dígitos). Mande a lista TODA de uma vez — é uma varredura só. |
| `texto` | string | Não | buscar: trecho do título do processo ou do nome do cliente (sem acento/maiúscula importa) |
| `contact_id` | string | Não | list/count: filtrar pelos processos de um cliente (id do contato) |
| `tag_id` | string | Não | list/count: filtrar por etiqueta (id; ver astrea_etiquetas) |
| `status` | string | Não | Situação do processo. "Active"=em andamento (acervo ativo). "Inactive"=encerrados/baixados/arquivados (use este para o acervo encerrado). "Archived"=arquivados manualmente (raro). "All"=todos (ativos + encerrados). Omitido: "Active" em list/count/por_cliente/novos_por_mes; "All" em buscar (achar o processo vale mais que filtrar situação). (Active, Inactive, Archived, All) |
| `limit` | integer | Não | list: itens por página. buscar: teto de resultados do `texto` |
| `cursor` | string | Não | list: cursor da página anterior (paginação); omita na 1ª página |
| `top_n` | integer | Não | por_cliente: limita aos N clientes com mais processos |
| `contact_ids` | string[] | Não | Bulk mode: multiple values for contact_id |
| `tag_ids` | string[] | Não | Bulk mode: multiple values for tag_id |

#### `astrea_processos_list`

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. _(POST /api/astrea/processos/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `numeros` | string[] | Não | buscar: números CNJ a localizar (ex.: ["0000020-12.2023.5.23.0101"]). Aceita o número parcial (mínimo 4 dígitos); a máscara é ignorada (compara só dígitos). Mande a lista TODA de uma vez — é uma varredura só. |
| `texto` | string | Não | buscar: trecho do título do processo ou do nome do cliente (sem acento/maiúscula importa) |
| `contact_id` | string | Não | list/count: filtrar pelos processos de um cliente (id do contato) |
| `tag_id` | string | Não | list/count: filtrar por etiqueta (id; ver astrea_etiquetas) |
| `status` | string | Não | Situação do processo. "Active"=em andamento (acervo ativo). "Inactive"=encerrados/baixados/arquivados (use este para o acervo encerrado). "Archived"=arquivados manualmente (raro). "All"=todos (ativos + encerrados). Omitido: "Active" em list/count/por_cliente/novos_por_mes; "All" em buscar (achar o processo vale mais que filtrar situação). (Active, Inactive, Archived, All) |
| `limit` | integer | Não | list: itens por página. buscar: teto de resultados do `texto` |
| `cursor` | string | Não | list: cursor da página anterior (paginação); omita na 1ª página |
| `top_n` | integer | Não | por_cliente: limita aos N clientes com mais processos |
| `contact_ids` | string[] | Não | Bulk mode: multiple values for contact_id |
| `tag_ids` | string[] | Não | Bulk mode: multiple values for tag_id |

#### `astrea_processos_novos_por_mes`

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. _(POST /api/astrea/processos/novos/por/mes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `numeros` | string[] | Não | buscar: números CNJ a localizar (ex.: ["0000020-12.2023.5.23.0101"]). Aceita o número parcial (mínimo 4 dígitos); a máscara é ignorada (compara só dígitos). Mande a lista TODA de uma vez — é uma varredura só. |
| `texto` | string | Não | buscar: trecho do título do processo ou do nome do cliente (sem acento/maiúscula importa) |
| `contact_id` | string | Não | list/count: filtrar pelos processos de um cliente (id do contato) |
| `tag_id` | string | Não | list/count: filtrar por etiqueta (id; ver astrea_etiquetas) |
| `status` | string | Não | Situação do processo. "Active"=em andamento (acervo ativo). "Inactive"=encerrados/baixados/arquivados (use este para o acervo encerrado). "Archived"=arquivados manualmente (raro). "All"=todos (ativos + encerrados). Omitido: "Active" em list/count/por_cliente/novos_por_mes; "All" em buscar (achar o processo vale mais que filtrar situação). (Active, Inactive, Archived, All) |
| `limit` | integer | Não | list: itens por página. buscar: teto de resultados do `texto` |
| `cursor` | string | Não | list: cursor da página anterior (paginação); omita na 1ª página |
| `top_n` | integer | Não | por_cliente: limita aos N clientes com mais processos |
| `contact_ids` | string[] | Não | Bulk mode: multiple values for contact_id |
| `tag_ids` | string[] | Não | Bulk mode: multiple values for tag_id |

#### `astrea_processos_por_cliente`

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. _(POST /api/astrea/processos/por/cliente)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `numeros` | string[] | Não | buscar: números CNJ a localizar (ex.: ["0000020-12.2023.5.23.0101"]). Aceita o número parcial (mínimo 4 dígitos); a máscara é ignorada (compara só dígitos). Mande a lista TODA de uma vez — é uma varredura só. |
| `texto` | string | Não | buscar: trecho do título do processo ou do nome do cliente (sem acento/maiúscula importa) |
| `contact_id` | string | Não | list/count: filtrar pelos processos de um cliente (id do contato) |
| `tag_id` | string | Não | list/count: filtrar por etiqueta (id; ver astrea_etiquetas) |
| `status` | string | Não | Situação do processo. "Active"=em andamento (acervo ativo). "Inactive"=encerrados/baixados/arquivados (use este para o acervo encerrado). "Archived"=arquivados manualmente (raro). "All"=todos (ativos + encerrados). Omitido: "Active" em list/count/por_cliente/novos_por_mes; "All" em buscar (achar o processo vale mais que filtrar situação). (Active, Inactive, Archived, All) |
| `limit` | integer | Não | list: itens por página. buscar: teto de resultados do `texto` |
| `cursor` | string | Não | list: cursor da página anterior (paginação); omita na 1ª página |
| `top_n` | integer | Não | por_cliente: limita aos N clientes com mais processos |
| `contact_ids` | string[] | Não | Bulk mode: multiple values for contact_id |
| `tag_ids` | string[] | Não | Bulk mode: multiple values for tag_id |

#### `astrea_responsaveis`

Lista os usuários (membros) do escritório no Astrea — id, nome, e-mail. _(POST /api/astrea/responsaveis)_

#### `astrea_tarefa_comentarios`

Lê os COMENTÁRIOS de uma tarefa do Astrea, como aparecem no painel da tarefa: texto completo, autor, data e anexos de cada comentário. _(POST /api/astrea/tarefa/comentarios)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `task_id` | string | Sim | id da tarefa (ver astrea_tarefas_listar) |
| `incluir_automaticos` | boolean | Não | true = inclui registros automáticos do Astrea |
| `limite` | integer | Não | quantos comentários, dos mais recentes |
| `task_ids` | string[] | Não | Bulk mode: multiple values for task_id |

#### `astrea_tarefa_criar`

Cria uma TAREFA vinculada a um processo no Astrea. _(POST /api/astrea/tarefa/criar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_id` | string | Sim | id do processo (ver astrea_processos) |
| `description` | string | Sim | descrição da tarefa |
| `due_date` | string | Não | prazo (ISO, ex.: 2026-07-10); omita para sem prazo. Obrigatório com repeat (é a 1ª ocorrência). |
| `responsible_id` | string | Não | id do responsável (ver astrea_responsaveis); omita para o usuário da integração |
| `repeat` | object | Não | recorrência: cria a SÉRIE inteira numa só chamada (cada ocorrência é uma tarefa/compromisso independente, editável/excluível individualmente). Omita para um único item. |
| `kanban_id` | string | Não | quadro kanban (ver astrea_kanbans); exige due_date |
| `column_id` | string | Não | coluna do quadro (ver astrea_kanbans); exige due_date |
| `prazo_id` | string | Não | id de um prazo processual existente para vincular a tarefa a ele (ver astrea_prazo_criar / astrea_agenda) |
| `audiencia_id` | string | Não | id de uma audiência existente para vincular a tarefa a ela (ver astrea_audiencia_criar / astrea_agenda) |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |
| `responsible_ids` | string[] | Não | Bulk mode: multiple values for responsible_id |
| `kanban_ids` | string[] | Não | Bulk mode: multiple values for kanban_id |
| `column_ids` | string[] | Não | Bulk mode: multiple values for column_id |
| `prazo_ids` | string[] | Não | Bulk mode: multiple values for prazo_id |
| `audiencia_ids` | string[] | Não | Bulk mode: multiple values for audiencia_id |

#### `astrea_tarefa_editar`

Edita uma TAREFA existente no Astrea (altera no lugar, sem duplicar). _(POST /api/astrea/tarefa/editar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `task_id` | string | Sim | id da tarefa (de astrea_tarefa_criar) |
| `case_id` | string | Sim | id do processo da tarefa (ver astrea_processos) |
| `description` | string | Não | nova descrição |
| `due_date` | string | Não | novo prazo (AAAA-MM-DD); string vazia remove o prazo |
| `responsible_id` | string | Não | novo responsável (ver astrea_responsaveis) |
| `task_ids` | string[] | Não | Bulk mode: multiple values for task_id |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |
| `responsible_ids` | string[] | Não | Bulk mode: multiple values for responsible_id |

#### `astrea_tarefa_etiquetar_aplicar`

Aplica ou remove etiquetas (tags) em TAREFAS do Astrea — uma ou várias tarefas numa só chamada. _(POST /api/astrea/tarefa/etiquetar/aplicar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `task_ids` | string[] | Sim | ids das tarefas (ver astrea_agenda_global / astrea_tarefa_criar). Até 100 por chamada. |
| `tag_ids` | string[] | Sim | ids das etiquetas a aplicar/remover (ver astrea_etiquetas). |

#### `astrea_tarefa_etiquetar_remover`

Aplica ou remove etiquetas (tags) em TAREFAS do Astrea — uma ou várias tarefas numa só chamada. _(POST /api/astrea/tarefa/etiquetar/remover)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `task_ids` | string[] | Sim | ids das tarefas (ver astrea_agenda_global / astrea_tarefa_criar). Até 100 por chamada. |
| `tag_ids` | string[] | Sim | ids das etiquetas a aplicar/remover (ver astrea_etiquetas). |

#### `astrea_tarefa_excluir`

Exclui uma TAREFA do Astrea. _(POST /api/astrea/tarefa/excluir)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `task_id` | string | Sim | id da tarefa (de astrea_tarefa_criar) |
| `case_id` | string | Sim | id do processo da tarefa (ver astrea_processos) |
| `task_ids` | string[] | Não | Bulk mode: multiple values for task_id |
| `case_ids` | string[] | Não | Bulk mode: multiple values for case_id |

#### `astrea_tarefa_mover`

Move uma ou várias TAREFAS para outra coluna do kanban do Astrea (o mesmo que arrastar o cartão na tela) — ex.: de "A fazer" para "Em andamento" ou para a coluna de concluídas. _(POST /api/astrea/tarefa/mover)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `task_ids` | string[] | Sim | ids das tarefas a mover (até 50) |
| `column_id` | string | Sim | coluna de destino (ver astrea_kanbans) |
| `kanban_id` | string | Não | quadro da coluna; omita para descobrir pela coluna |

#### `astrea_tarefas_listar`

Lista TAREFAS do Astrea sem depender de agenda — inclusive as SEM PRAZO, que astrea_agenda nunca mostra. _(POST /api/astrea/tarefas/listar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `case_ids` | string[] | Não | ids dos processos (ver astrea_processos) |
| `sem_prazo` | boolean | Não | true = só tarefas sem prazo da conta inteira (paginado) |
| `date_from` | string | Não | início da janela, AAAA-MM-DD (tarefas com prazo) |
| `date_to` | string | Não | fim da janela, AAAA-MM-DD (tarefas com prazo) |
| `status` | string | Não | abertas (padrão), concluídas ou todas (IN_PROGRESS, DONE, ALL) |
| `responsible_id` | string | Não | só tarefas deste responsável (ver astrea_responsaveis) |
| `tag_id` | string | Não | só tarefas com esta etiqueta (ver astrea_etiquetas) |
| `limit` | integer | Não | itens por página (só sem_prazo) |
| `cursor` | string | Não | cursor da página anterior (só sem_prazo); omita na 1ª |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_astrea` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
