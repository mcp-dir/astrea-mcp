# Ferramentas

Astrea (Aurum) expõe 47 ferramentas.

### 1. `astrea_conta`
**Input**: nenhum input

Conta do escritório no Astrea: plano contratado (Light/Up/Smart/Company/VIP), status (trial/ativo), dias de trial restantes, tenant e perfil.

### 2. `astrea_processos_buscar`
**Input**: `numeros` (opcional), `texto` (opcional), `contact_id` (opcional), `tag_id` (opcional), `status` (opcional), `limit` (opcional), `cursor` (opcional), `top_n` (opcional), `contact_ids` (opcional), `tag_ids` (opcional)

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. Ações: - buscar: ACHA o processo pelo NÚMERO CNJ (ou trecho dele) e/ou por texto do título/cliente, devolvendo o id interno que as outras tools…

### 3. `astrea_processos_list`
**Input**: `numeros` (opcional), `texto` (opcional), `contact_id` (opcional), `tag_id` (opcional), `status` (opcional), `limit` (opcional), `cursor` (opcional), `top_n` (opcional), `contact_ids` (opcional), `tag_ids` (opcional)

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. Ações: - buscar: ACHA o processo pelo NÚMERO CNJ (ou trecho dele) e/ou por texto do título/cliente, devolvendo o id interno que as outras tools…

### 4. `astrea_processos_count`
**Input**: `numeros` (opcional), `texto` (opcional), `contact_id` (opcional), `tag_id` (opcional), `status` (opcional), `limit` (opcional), `cursor` (opcional), `top_n` (opcional), `contact_ids` (opcional), `tag_ids` (opcional)

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. Ações: - buscar: ACHA o processo pelo NÚMERO CNJ (ou trecho dele) e/ou por texto do título/cliente, devolvendo o id interno que as outras tools…

### 5. `astrea_processos_por_cliente`
**Input**: `numeros` (opcional), `texto` (opcional), `contact_id` (opcional), `tag_id` (opcional), `status` (opcional), `limit` (opcional), `cursor` (opcional), `top_n` (opcional), `contact_ids` (opcional), `tag_ids` (opcional)

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. Ações: - buscar: ACHA o processo pelo NÚMERO CNJ (ou trecho dele) e/ou por texto do título/cliente, devolvendo o id interno que as outras tools…

### 6. `astrea_processos_novos_por_mes`
**Input**: `numeros` (opcional), `texto` (opcional), `contact_id` (opcional), `tag_id` (opcional), `status` (opcional), `limit` (opcional), `cursor` (opcional), `top_n` (opcional), `contact_ids` (opcional), `tag_ids` (opcional)

Processos (casos) no Astrea. Respostas COMPACTAS pra economizar contexto. Ações: - buscar: ACHA o processo pelo NÚMERO CNJ (ou trecho dele) e/ou por texto do título/cliente, devolvendo o id interno que as outras tools…

### 7. `astrea_clientes`
**Input**: `busca` (opcional), `cliente_id` (opcional), `limit` (opcional), `cursor` (opcional), `cliente_ids` (opcional)

Clientes/contatos do escritório no Astrea.

### 8. `astrea_cliente_criar`
**Input**: `tipo`, `nome`, `cpf_cnpj` (opcional), `nome_fantasia` (opcional), `rg_ie` (opcional), `telefones` (opcional), `emails` (opcional), `endereco` (opcional), `etiquetas` (opcional), `observacoes` (opcional), `classificacao` (opcional), `representante` (opcional), `permitir_duplicado` (opcional)

Cadastra um cliente (pessoa física ou jurídica) no Astrea, com os dados completos.

### 9. `astrea_cliente_editar`
**Input**: `cliente_id`, `nome` (opcional), `cpf_cnpj` (opcional), `nome_fantasia` (opcional), `rg_ie` (opcional), `telefones` (opcional), `remover_telefones` (opcional), `emails` (opcional), `remover_emails` (opcional), `endereco` (opcional), `endereco_novo` (opcional), `etiquetas` (opcional), `remover_etiquetas` (opcional), `observacoes` (opcional), `classificacao` (opcional), `representante` (opcional), `remover_representante` (opcional), `permitir_duplicado` (opcional), `cliente_ids` (opcional)

Completa ou altera um cliente existente no Astrea (ex.: o cliente criado só com o nome ao abrir um caso).

### 10. `astrea_agenda_global`
**Input**: `date_from`, `date_to`

Agenda do escritório no Astrea — audiências (HEARING), reuniões/eventos (EVENT), prazos (DEADLINE) e tarefas (TASK).

### 11. `astrea_agenda_por_cliente`
**Input**: `date_from`, `date_to`

Agenda do escritório no Astrea — audiências (HEARING), reuniões/eventos (EVENT), prazos (DEADLINE) e tarefas (TASK).

### 12. `astrea_andamentos`
**Input**: `case_id`, `only_manual` (opcional), `limit` (opcional), `case_ids` (opcional)

Andamentos (timeline/histórico) de um processo no Astrea — base para gerar relatórios ao cliente.

### 13. `astrea_etiquetas`
**Input**: nenhum input

Lista as etiquetas (tags) do Astrea — id, label, cor, restrictions (CASES/TASKS/APPOINTMENTS).

### 14. `astrea_financeiro_honorarios`
**Input**: `case_id`, `case_ids` (opcional)

Resumo financeiro de um processo no Astrea.

### 15. `astrea_financeiro_despesas`
**Input**: `case_id`, `case_ids` (opcional)

Resumo financeiro de um processo no Astrea.

### 16. `astrea_etiquetar_aplicar`
**Input**: `case_ids`, `tag_ids`

Aplica ou remove etiquetas (tags) em PROCESSOS do Astrea, EM LOTE — use para classificar/higienizar a carteira (ex.: marcar a área de centenas de processos de uma vez).

### 17. `astrea_etiquetar_remover`
**Input**: `case_ids`, `tag_ids`

Aplica ou remove etiquetas (tags) em PROCESSOS do Astrea, EM LOTE — use para classificar/higienizar a carteira (ex.: marcar a área de centenas de processos de uma vez).

### 18. `astrea_andamento_criar`
**Input**: `case_id`, `description`, `date` (opcional), `responsible_id` (opcional), `case_ids` (opcional), `responsible_ids` (opcional)

Lança um andamento (histórico) MANUAL num processo do Astrea — registra um ato/observação na timeline do processo (não é captura automática do tribunal).

### 19. `astrea_documento_upload`
**Input**: `case_id`, `attachments`, `description` (opcional), `responsible_id` (opcional), `permitir_duplicado` (opcional), `case_ids` (opcional), `responsible_ids` (opcional)

Anexa um DOCUMENTO a um processo do Astrea (PDF de petição, comprovante, certidão, decisão, etc.).

### 20. `astrea_modelos`
**Input**: nenhum input

Lista os MODELOS de documento cadastrados no Astrea (procuração, contrato de honorários, petição, etc.).

### 21. `astrea_documento_gerar`
**Input**: `model`, `case_id`, `title` (opcional), `responsible_id` (opcional), `case_ids` (opcional), `responsible_ids` (opcional)

Gera um documento a partir de um MODELO cadastrado no Astrea e o vincula ao processo (área Documentos).

### 22. `astrea_encerrar`
**Input**: `case_ids`, `conviction_amount` (opcional), `unlink_from_court` (opcional)

Encerra (inativa) processos no Astrea, EM LOTE — marca a situação como encerrado (as informações continuam disponíveis para consulta).

### 23. `astrea_processo_editar`
**Input**: `case_id`, `objeto` (opcional), `conviction_amount` (opcional), `case_ids` (opcional)

Edita campos de UM processo no Astrea.

### 24. `astrea_processo_criar`
**Input**: `titulo`, `customer_id` (opcional), `customer_nome` (opcional), `qualificacao` (opcional), `polo` (opcional), `responsavel_id` (opcional), `objeto` (opcional), `valor_causa` (opcional), `valor_condenacao` (opcional), `numero_cnj` (opcional), `tribunal` (opcional), `vara` (opcional), `tipo_acao` (opcional), `data_distribuicao` (opcional), `instancia` (opcional), `tag_ids` (opcional)

Cria um PROCESSO judicial novo no Astrea (fecha a paridade CRUD com astrea_processo_editar/astrea_encerrar).

### 25. `astrea_caso_criar`
**Input**: `titulo`, `customer_id` (opcional), `customer_nome` (opcional), `qualificacao` (opcional), `polo` (opcional), `responsavel_id` (opcional), `objeto` (opcional), `valor_envolvido` (opcional), `data_abertura` (opcional), `tag_ids` (opcional)

Cria um CASO extrajudicial/consultivo novo no Astrea.

### 26. `astrea_tarefa_criar`
**Input**: `case_id`, `description`, `due_date` (opcional), `responsible_id` (opcional), `repeat` (opcional), `kanban_id` (opcional), `column_id` (opcional), `prazo_id` (opcional), `audiencia_id` (opcional), `case_ids` (opcional), `responsible_ids` (opcional), `kanban_ids` (opcional), `column_ids` (opcional), `prazo_ids` (opcional), `audiencia_ids` (opcional)

Cria uma TAREFA vinculada a um processo no Astrea.

### 27. `astrea_prazo_criar`
**Input**: `case_id`, `title`, `due_date` (opcional), `dias` (opcional), `contagem` (opcional), `data_inicial` (opcional), `considerar_recesso` (opcional), `responsible_id` (opcional), `comments` (opcional), `tag_ids` (opcional), `tarefas` (opcional)

Cria um PRAZO processual no Astrea (aparece como prazo na agenda e nos relatórios de prazos, não como tarefa solta), vinculado a um processo ou caso, e opcionalmente as TAREFAS que dependem dele, tudo numa chamada (ex…

### 28. `astrea_prazo_editar`
**Input**: `prazo_id`, `title` (opcional), `due_date` (opcional), `dias` (opcional), `contagem` (opcional), `data_inicial` (opcional), `considerar_recesso` (opcional), `mover_tarefas` (opcional), `comments` (opcional), `responsible_id` (opcional), `tag_ids` (opcional)

Edita um PRAZO processual do Astrea no lugar, PRESERVANDO o prazo_id (mudar data fatal, título, responsável, observações ou etiquetas).

### 29. `astrea_prazo_cancelar`
**Input**: `prazo_id`, `motivo`, `prazo_ids` (opcional)

CANCELA um PRAZO processual no Astrea com MOTIVO (ex.: a controladoria cancela o prazo de uma apelação porque cabem embargos de declaração).

### 30. `astrea_prazo_excluir`
**Input**: `prazo_id`, `prazo_ids` (opcional)

EXCLUI um PRAZO processual do Astrea de vez (ex.: prazo lançado em duplicidade ou por engano).

### 31. `astrea_audiencia_criar`
**Input**: `case_id`, `title`, `start`, `end` (opcional), `modalidade` (opcional), `location` (opcional), `forum` (opcional), `sala` (opcional), `responsible_id` (opcional), `comments` (opcional), `tarefas` (opcional), `case_ids` (opcional), `responsible_ids` (opcional)

Cria uma AUDIÊNCIA no Astrea (aparece como audiência na agenda, no filtro e nos relatórios de audiências), vinculada a um processo ou caso, e opcionalmente as TAREFAS de preparação dela, tudo numa chamada.

### 32. `astrea_audiencia_editar`
**Input**: `hearing_id`, `title` (opcional), `start` (opcional), `end` (opcional), `modalidade` (opcional), `location` (opcional), `forum` (opcional), `sala` (opcional), `comments` (opcional), `responsible_id` (opcional), `hearing_ids` (opcional), `responsible_ids` (opcional)

Edita uma AUDIÊNCIA do Astrea no lugar, PRESERVANDO o hearing_id (redesignar data/hora, mudar modalidade, local/link, fórum, sala, responsável, título ou observações).

### 33. `astrea_audiencia_excluir`
**Input**: `hearing_id`, `hearing_ids` (opcional)

Exclui uma AUDIÊNCIA do Astrea.

### 34. `astrea_compromisso_criar`
**Input**: `case_id`, `title`, `start`, `end` (opcional), `all_day` (opcional), `location` (opcional), `responsible_id` (opcional), `repeat` (opcional), `case_ids` (opcional), `responsible_ids` (opcional)

Cria um COMPROMISSO/evento na agenda, vinculado a um processo no Astrea.

### 35. `astrea_responsaveis`
**Input**: nenhum input

Lista os usuários (membros) do escritório no Astrea — id, nome, e-mail.

### 36. `astrea_tarefa_editar`
**Input**: `task_id`, `case_id`, `description` (opcional), `due_date` (opcional), `responsible_id` (opcional), `task_ids` (opcional), `case_ids` (opcional), `responsible_ids` (opcional)

Edita uma TAREFA existente no Astrea (altera no lugar, sem duplicar).

### 37. `astrea_tarefa_excluir`
**Input**: `task_id`, `case_id`, `task_ids` (opcional), `case_ids` (opcional)

Exclui uma TAREFA do Astrea. - task_id: id da tarefa (retornado em astrea_tarefa_criar). - case_id: id do processo da tarefa (para localizá-la).

### 38. `astrea_tarefa_etiquetar_aplicar`
**Input**: `task_ids`, `tag_ids`

Aplica ou remove etiquetas (tags) em TAREFAS do Astrea — uma ou várias tarefas numa só chamada.

### 39. `astrea_tarefa_etiquetar_remover`
**Input**: `task_ids`, `tag_ids`

Aplica ou remove etiquetas (tags) em TAREFAS do Astrea — uma ou várias tarefas numa só chamada.

### 40. `astrea_compromisso_editar`
**Input**: `appointment_id`, `title` (opcional), `start` (opcional), `end` (opcional), `all_day` (opcional), `location` (opcional), `responsible_id` (opcional), `appointment_ids` (opcional), `responsible_ids` (opcional)

Edita um COMPROMISSO/evento da agenda do Astrea (altera no lugar, PRESERVANDO o appointment_id).

### 41. `astrea_kanbans`
**Input**: nenhum input

Lista os quadros KANBAN de tarefas do escritório no Astrea, com as colunas de cada um (id, nome, tipo: BACKLOG = entrada, DONE = concluído).

### 42. `astrea_tarefas_listar`
**Input**: `case_ids` (opcional), `sem_prazo` (opcional), `date_from` (opcional), `date_to` (opcional), `status` (opcional), `responsible_id` (opcional), `tag_id` (opcional), `limit` (opcional), `cursor` (opcional)

Lista TAREFAS do Astrea sem depender de agenda — inclusive as SEM PRAZO, que astrea_agenda nunca mostra.

### 43. `astrea_tarefa_comentarios`
**Input**: `task_id`, `incluir_automaticos` (opcional), `limite` (opcional), `task_ids` (opcional)

Lê os COMENTÁRIOS de uma tarefa do Astrea, como aparecem no painel da tarefa: texto completo, autor, data e anexos de cada comentário.

### 44. `astrea_evento_comentarios`
**Input**: `tipo`, `id`, `incluir_automaticos` (opcional), `limite` (opcional), `ids` (opcional)

Lê os COMENTÁRIOS de um prazo, audiência, compromisso ou andamento do Astrea: texto completo, autor, data e anexos de cada comentário.

### 45. `astrea_anexo_baixar`
**Input**: `anexo_ref`, `nome` (opcional)

Baixa um ANEXO de comentário do Astrea (PDF, documento, imagem…) e devolve em files[] com download_url e file_id; arquivo de texto pode ser lido com arquivo_ler.

### 46. `astrea_tarefa_mover`
**Input**: `task_ids`, `column_id`, `kanban_id` (opcional)

Move uma ou várias TAREFAS para outra coluna do kanban do Astrea (o mesmo que arrastar o cartão na tela) — ex.: de "A fazer" para "Em andamento" ou para a coluna de concluídas.

### 47. `astrea_compromisso_excluir`
**Input**: `appointment_id`, `appointment_ids` (opcional)

Exclui um COMPROMISSO/evento da agenda do Astrea.

## Prompts de exemplo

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
