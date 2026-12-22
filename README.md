# Webhooks de mudança de status de pedidos

## Sobre o desafio

Atlas Comercial, MaxDistribuição e Nova Cargo querem receber as mudanças de status dos seus pedidos sem consultar o OMS repetidamente. A decisão técnica foi tomada numa reunião de 55 minutos entre tech lead, produto, engenharia e segurança, mas só existe a [transcrição](TRANSCRICAO.md). A tarefa é transformar essa transcrição, junto com o código do OMS (Node.js, TypeScript, Prisma e MySQL), em um pacote de design docs acionável: PRD, RFC, FDD, seis ADRs e um tracker de rastreabilidade.

A entrega é só documental: `src/`, `prisma/`, `tests/`, configurações e a transcrição continuam idênticos ao commit base `e7f6311`. Tudo o que os documentos afirmam aponta para uma fala `[hh:mm] Nome` ou para um arquivo real; o que é escolha de desenho sem origem na reunião aparece marcado como **proposta**. Enunciado original: [README da base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia/blob/e7f6311b96ee3b21bf8cb7077f53a6e4045143eb/README.md).

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| Codex (OpenAI), agente com acesso ao repositório | Sessão de 19/12/2026: leu enunciado, transcrição e código, gerou a primeira versão de todos os documentos e criou um subagente revisor que conferiu o pacote contra a transcrição e o código. Em 21/12/2026, uma sessão do Codex revisou a seção de compatibilidade de `changeStatus` (commit `62e982e`). |
| Claude Code (Anthropic), agente com acesso ao repositório | Ciclo de correção de 21/12/2026, a partir de uma avaliação estruturada do pacote: modelo de dados e estrutura de arquivos no FDD, ADRs em MADR completo, um cabeçalho por seção exigida, premissa sobre as "5 tentativas", tracker reconstruído e script de autoverificação. |

## Workflow adotado

1. **Fontes primeiro.** A IA leu o enunciado, a transcrição inteira e o código (`order.service.ts`, `order.status.ts`, `auth.middleware.ts`, erros, `schema.prisma`, `routes/index.ts`) antes de escrever.
2. **Separar decidido, descartado e adiado.** As seis decisões viraram ADRs; o que foi descartado foi para "Alternativas" (RFC e ADRs); o que foi adiado foi para "Fora de escopo" (PRD) e "Questões em aberto" (RFC e FDD).
3. **Documentos.** Na primeira passada, o Codex gerou todos os documentos de uma vez, sem seguir a ordem sugerida pelo enunciado. No ciclo de correção, a ordem foi ADRs → FDD → PRD → Tracker → README.
4. **Rastreabilidade como filtro.** Cada item com ID ganhou uma linha no tracker. Item sem fala ou arquivo que o sustente foi removido ou marcado como proposta.
5. **Verificação automática.** Um script confere as falas, os caminhos de código, os links, a cobertura do tracker, as seções obrigatórias e se o código continua intacto ([VALIDACAO.md](docs/VALIDACAO.md)).

## Prompts customizados

**Como os prompts foram registrados.** O log local da sessão do Codex (`~/.codex/sessions/2026/12/19/`) mostra que as instruções humanas foram curtas e de alto nível. O agente produziu os documentos a partir delas. As instruções que o agente principal passou ao subagente revisor ficaram cifradas no log e não podem ser reproduzidas aqui. Por isso esta seção separa três coisas: (a) instruções reais, copiadas do log; (b) a instrução real do ciclo de correção; (c) **modelos de prompt recomendados**, reconstruídos depois a partir do que o processo precisou. Os modelos **não** são cópia de prompts usados.

**(a) Instruções reais na sessão do Codex (19/12/2026, texto literal):**

```text
Vamos começar. Crie uma pasta em repositorio_git_mba para essa entrega. Essa será a que vou subir no github com as minhas evdências. Suba tb no meu docker desktop. Crie contaniners para não deixar jogado e dificil de eu acompanhar. Preciso de qualidade nessas entregas, ao final, rode um agente validador q seria o papel do meu avaliador para aceitar a entrega.
```

```text
Vamos continuar!
Um projeto por vez, com as mesmas regras de qualidade e entrega.
```

**(b) Instrução real do ciclo de correção (Claude Code, 21/12/2026, trecho literal):**

```text
Corrija 04.05-01..09: FDD com Modelo de dados e Estrutura de arquivos (worker, outbox/DLQ, estados, índices) a partir da transcrição [09:08]-[09:28]; ADRs em MADR completo; um cabeçalho por seção exigida em PRD e FDD; premissa explícita sobre "5 tentativas"; tracker com tipos corretos e linhas faltantes (cada linha com [hh:mm] Nome que exista de fato ou caminho de código existente); `src/routes/index.ts`.
```

**(c) Modelos de prompt recomendados (reconstruídos, não usados literalmente):**

```text
Leia TRANSCRICAO.md inteira. Monte três listas: DECIDIDO, DESCARTADO e ADIADO.
Para cada item, cite o [hh:mm] e o nome de quem decidiu ou encerrou o assunto.
Não inclua nada que não tenha fala correspondente. Marque como AMBÍGUO o que
tiver duas leituras possíveis (por exemplo, "5 tentativas" contra 5 intervalos).
```

```text
Escreva o ADR da decisão <X> em MADR: metadados (status, data, decisores,
consultados), contexto, drivers, opções consideradas com prós e contras de cada
uma, decisão, consequências positivas e negativas e como confirmar. Use só
alternativas da transcrição; se acrescentar uma plausível, marque como "não
discutida". Cite pelo menos um arquivo real do código.
```

```text
Para cada item com ID em PRD, RFC e FDD, gere uma linha do tracker no formato
ID | Documento | Tipo | Resumo | Fonte | Localização. Localização deve ser um
"[hh:mm] Nome" que exista literalmente na transcrição ou um caminho de arquivo
que exista no repositório. Liste à parte os itens para os quais não há fonte.
```

## Iterações e ajustes

Foram **cinco ciclos**. Os quatro primeiros estão nos commits; o quinto está nas alterações atuais. Os commits de 19/12 foram criados pelo agente em cerca de um minuto, ao fim da sessão, e por isso aparecem com horários colados. O histórico não foi reescrito.

| Ciclo | Quando | O que mudou | Registro |
|---|---|---|---|
| 1 | 19/12/2026, ~11:57 a 12:01 | Codex gera PRD, RFC, FDD, 6 ADRs, tracker e README | `f68851b` |
| 2 | 19/12/2026, ~12:01 | Subagente revisor aponta 3 ajustes no tracker (abaixo) | `110a02a` |
| 3 | 19/12/2026, ~12:03 | Nova conferência do revisor, sem novos apontamentos | `d70477d` |
| 4 | 21/12/2026, ~10:40 | Compatibilidade de `changeStatus` e cenários de regressão no FDD | `62e982e` |
| 5 | 21/12/2026 | Ciclo de correção a partir de uma avaliação estruturada (abaixo) | alterações atuais |

Ajustes concretos:

1. **Identidade do cliente (ciclo 2).** A primeira versão seguia a fala inicial de Marcos ("Customer_id implícito do JWT", [09:31]). A correção de Larissa às [09:32] e o JWT real (`sub`, `email`, `role` em `auth.middleware.ts`) mostraram que o `customer_id` vem explícito na requisição. O RF01 e o tracker passaram a citar [09:32] Larissa.
2. **Contagem de tentativas (ciclos 2 e 5).** A IA tratou "5 tentativas" e os cinco intervalos como a mesma coisa. Na revisão, a ambiguidade foi registrada, mas ficou em aberto. No ciclo 5 virou a premissa PREM-01 do FDD: 5 retentativas depois da chamada inicial, até 6 chamadas. A justificativa é a fala "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego), que só fecha com os cinco intervalos (14 h 36 min).
3. **Tracing apresentado como decisão (ciclo 2).** Correlacionar logs pelo `event_id` é proposta do FDD; a reunião só fundamenta o UUID para deduplicação. A linha do tracker passou a dizer isso.
4. **FDD sem modelo de dados (ciclo 5).** O FDD não tinha `src/worker.ts`, `npm run worker`, o módulo `webhooks/`, as tabelas de outbox e DLQ, os quatro estados nem os índices, todos discutidos entre [09:08] e [09:28]. Foram criadas as seções "Estrutura de arquivos" e "Modelo de dados", com diagrama de estados e a origem de cada campo.
5. **Arquivo errado (ciclo 5).** O FDD dizia que o roteador ficava em `app.ts`; no código ele fica em `src/routes/index.ts` (`buildApiRouter`). A integração foi separada em INT-08 (rotas) e INT-09 (`buildControllers` em `app.ts`).
6. **ADRs rasos (ciclo 5).** Os ADRs tinham ~150 palavras e os ADR-003 e ADR-004 tinham uma única alternativa. Foram reescritos em MADR completo, com metadados, drivers, prós e contras de cada opção e confirmação. As alternativas que não foram discutidas na reunião estão marcadas como "plausível, não discutida".
7. **Payload acima de 64 KB (ciclo 5).** A primeira leitura deixava em aberto o destino do evento. Agora o FDD registra o erro sem bloquear a mudança de status: o evento vai para a DLQ, sem truncar e sem enviar. Isso preserva o desacoplamento do ADR-001; o ponto segue como questão Q-04 para a revisão.
8. **Seções fundidas (ciclo 5).** PRD e FDD agora têm um cabeçalho para cada seção exigida pelo enunciado. O PRD ganhou seis cenários de uso e o OBJ01 passou a usar p95 (escolha de medição, marcada como proposta).

## Como navegar a entrega

| Ordem | Documento | Pergunta que responde |
|---|---|---|
| 1 | [PRD](docs/PRD.md) | Por que e o quê: problema, cenários, métricas, escopo, requisitos |
| 2 | [RFC](docs/RFC.md) | Qual arquitetura revisar, quais alternativas caíram e o que está em aberto |
| 3 | [ADRs](docs/adrs/README.md) | Por que cada decisão foi tomada e qual custo foi aceito |
| 4 | [FDD](docs/FDD.md) | Como construir: integração, arquivos, modelo de dados, fluxos, contratos, erros |
| 5 | [Tracker](docs/TRACKER.md) | De onde veio cada item (fala ou arquivo) |
| 6 | [Autoverificação](docs/VALIDACAO.md) | Como conferir automaticamente falas, caminhos, links e código intacto |
