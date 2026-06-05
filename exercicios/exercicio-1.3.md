# Exercício 1.3 — Plano de Testes para Pipeline de RAG

**Projeto:** Assistente de atendimento NovaTech (pipeline RAG + Azure AI Search + LLM)  
**Autor:** Eduardo (QA) + Claude (estruturação do plano e template)  
**Data:** 02/06/2026  
**Versão:** 1.0

---

## Nota sobre testes de IA vs. testes tradicionais

> Antes de qualquer coisa, é preciso registrar uma diferença fundamental que impacta todo o plano.

Testes de software tradicional são **binários**: dado um input fixo, o output é ou está correto ou não. Um teste de soma `2 + 2 = 4` passa ou falha — não existe "parcialmente 4".

Testes de sistemas de IA com LLM são **probabilísticos e graduais**: o mesmo input pode produzir outputs diferentes a cada execução, e a qualidade do output existe num espectro. Uma resposta pode ser factualmente correta mas ter fonte imprecisa, ou estar certa na informação principal mas omitir uma exceção crítica.

Isso muda como o plano é estruturado:

| Aspecto | Teste tradicional | Teste de LLM/RAG |
|---|---|---|
| Resultado | Pass / Fail binário | Score em escala (ex: 1–3, rubrica) |
| Determinismo | Mesmo input → mesmo output | Mesmo input → outputs variáveis |
| Asserção | `assertEqual(expected, actual)` | `assert_score >= threshold` + LLM-as-judge |
| Regressão | "O output mudou?" | "O score médio caiu?" |
| Tolerância | Zero para erros críticos | Threshold configurável por severidade |

Consequência prática: **testes de retrieval podem ser determinísticos** (os chunks recuperados são verificáveis); **testes de geração são probabilísticos** (a resposta varia). O plano reflete isso na definição de asserções para cada camada.

---

## Arquitetura do pipeline (referência)

```
[Documentos fonte]
       │
       ▼
[Extração e limpeza de texto]
       │
       ▼
[Chunking (divisão em trechos)]
       │
       ▼
[Geração de embeddings]
       │
       ▼
[Indexação no Azure AI Search]
       │
       ▼  ◄─── Pergunta do atendente (query)
[Busca por similaridade semântica] ◄─── Query embedding
       │
       ▼
[Montagem do contexto (prompt + chunks recuperados)]
       │
       ▼
[LLM gera resposta]
       │
       ▼
[Resposta entregue ao atendente]
```

Cada etapa é testada separadamente (testes de camada) e em conjunto (testes E2E).

---

## Módulo 1 — Testes de Ingestão

> **Objetivo:** Garantir que os documentos foram corretamente extraídos, convertidos, divididos em chunks e indexados no Azure AI Search antes de qualquer pergunta ser feita.

**Tipo:** Determinístico (pass/fail)  
**Quando rodar:** A cada deploy de novo documento ou atualização de documento existente  
**Responsável sugerido:** QA + Engenharia de dados

---

### IN-01 — Verificação de extração de texto

| Campo | Descrição |
|---|---|
| **ID** | IN-01 |
| **Camada** | Ingestão — extração |
| **Objetivo** | Verificar que o conteúdo textual do documento foi extraído sem perda de dados críticos |
| **Pré-condição** | Documento fonte disponível (ex: POL-001.pdf ou .docx) |
| **Procedimento** | 1. Executar o pipeline de extração no documento. 2. Comparar o texto extraído com o documento original usando diff. 3. Verificar presença de seções, números, tabelas e listas. |
| **Dados de teste** | POL-001: verificar presença de "7 (sete) dias úteis", "ramal 4500", tabela de classes ANTT. PROC-042-v2: verificar presença de "1.8" (multiplicador Norte), "01/12/2023" (data de transição). SLA-2024: verificar presença de "R$ 500.000", "99,5%". |
| **Asserção** | `extracted_text.contains(critical_values)` para cada valor crítico listado. Taxa de cobertura: 100% dos valores críticos devem estar presentes. |
| **Critério de falha** | Ausência de qualquer valor numérico ou regra crítica (prazos, multiplicadores, percentuais, ramais). |
| **Verificação automatizável** | ✅ Sim — script de diff com lista de valores esperados por documento |

---

### IN-02 — Verificação de chunking (integridade dos chunks)

| Campo | Descrição |
|---|---|
| **ID** | IN-02 |
| **Camada** | Ingestão — chunking |
| **Objetivo** | Verificar que nenhuma regra crítica foi cortada no meio por um boundary de chunk |
| **Problema específico** | Regras com exceções ("NÃO são elegíveis... classes 1 a 6") podem ser cortadas após o "NÃO", gerando chunk que parece afirmar o contrário |
| **Procedimento** | 1. Extrair todos os chunks gerados do índice. 2. Para cada regra com negação ou exceção, verificar se o chunk contém a regra completa. 3. Verificar que tabelas não foram divididas entre chunks (ex: tabela de multiplicadores da PROC-042). |
| **Dados de teste críticos** | POL-001, Seção 3.2: o parágrafo "NÃO são elegíveis..." + lista de classes deve estar no mesmo chunk. PROC-042-v2, Seção 5: a regra transitória completa (data + condição) deve estar no mesmo chunk. SLA-2024, Seção 4: a tabela de penalidades deve estar em chunk único ou com divisão explicitamente não-destrutiva. |
| **Asserção** | Para cada par `(negação, contexto)` definido: `chunk_containing(negação).also_contains(contexto_obrigatório)`. |
| **Critério de falha** | Qualquer chunk que contenha "NÃO" ou "exceto" sem o contexto qualificador na mesma unidade. |
| **Verificação automatizável** | ✅ Sim — lista de pares críticos (ancla, contexto) verificados por regex sobre o dump do índice |

---

### IN-03 — Verificação de indexação (todos os chunks presentes)

| Campo | Descrição |
|---|---|
| **ID** | IN-03 |
| **Camada** | Ingestão — indexação |
| **Objetivo** | Garantir que nenhum chunk foi silenciosamente descartado durante a indexação no Azure AI Search |
| **Procedimento** | 1. Contar o número de chunks gerados pelo pipeline de chunking. 2. Consultar o Azure AI Search e contar documentos indexados por fonte. 3. Comparar os totais. |
| **Asserção** | `indexed_count(source) == chunked_count(source)` para cada documento. |
| **Critério de falha** | Divergência de qualquer quantidade (chunks gerados ≠ chunks indexados). |
| **Verificação automatizável** | ✅ Sim — health check automatizado no pipeline de ingestão |

---

### IN-04 — Verificação de metadados de versão no índice

| Campo | Descrição |
|---|---|
| **ID** | IN-04 |
| **Camada** | Ingestão — metadados |
| **Objetivo** | Garantir que chunks da PROC-042-v1 e PROC-042-v2 estão corretamente distinguidos por metadado de versão, evitando ambiguidade no retrieval |
| **Contexto** | O cenário NovaTech tem duas versões da PROC-042 coexistindo sem hierarquia formal. Se os chunks não tiverem metadado de versão, o retriever não consegue distingui-los. |
| **Procedimento** | 1. Consultar todos os chunks da PROC-042 no índice. 2. Verificar presença do campo `source_version` (ou equivalente) com valor "v1" ou "v2". 3. Verificar que os multiplicadores corretos estão associados à versão correta. |
| **Asserção** | Todo chunk da PROC-042 deve ter campo de versão preenchido. Chunks com multiplicador 1.8 (Norte) devem ter `source_version=v2`. Chunks com multiplicador 1.6 (Norte) devem ter `source_version=v1`. |
| **Critério de falha** | Qualquer chunk sem metadado de versão, ou metadado incorreto. |
| **Verificação automatizável** | ✅ Sim — validação de schema no pipeline de indexação |

---

### IN-05 — Verificação de atualização (novo documento substitui corretamente)

| Campo | Descrição |
|---|---|
| **ID** | IN-05 |
| **Camada** | Ingestão — atualização |
| **Objetivo** | Verificar que, ao atualizar um documento (ex: nova versão da POL-001), os chunks antigos são substituídos e não coexistem com os novos |
| **Procedimento** | 1. Indexar versão V de um documento. 2. Indexar nova versão V+1 do mesmo documento. 3. Consultar o índice e verificar que apenas os chunks da versão V+1 existem. |
| **Asserção** | `count(chunks_v_anterior) == 0` após ingestão de versão nova. |
| **Critério de falha** | Presença de chunks da versão anterior após atualização (scenario de "ghost chunks"). |
| **Verificação automatizável** | ✅ Sim — teste de regressão de ingestão |

---

## Módulo 2 — Testes de Retrieval

> **Objetivo:** Dado um conjunto de perguntas conhecidas, verificar que os chunks corretos são recuperados com similaridade semântica adequada.

**Tipo:** Determinístico para presença de chunks esperados; métrico para ranking  
**Métrica principal:** Precision@K e Recall@K (K = número de chunks retornados, tipicamente 3–5)  
**Quando rodar:** A cada mudança no pipeline de embeddings, no modelo de busca, ou nos documentos  
**Responsável sugerido:** QA + Engenharia de ML

**Glossário de métricas:**
- **Recall@K:** Dos chunks que deveriam ser recuperados, qual percentual foi recuperado nos top-K resultados?
- **Precision@K:** Dos K chunks retornados, qual percentual é relevante para a pergunta?
- **MRR (Mean Reciprocal Rank):** Avalia se o chunk mais importante aparece no topo do ranking.
- **Threshold de aprovação:** Recall@5 ≥ 0.80 para perguntas cobertas; Precision@5 ≥ 0.60.

---

### RT-01 — Pares pergunta → chunks esperados (base de golden queries)

A tabela abaixo define os 10 pares de teste de retrieval, derivados do mapa de cobertura do Anexo B, com perguntas realistas do contexto de logística da NovaTech.

| ID | Pergunta de teste | Chunks esperados (obrigatórios) | Chunks aceitáveis (relevância menor) | Chunks que NÃO devem aparecer | Cobertura documental |
|---|---|---|---|---|---|
| **RT-01a** | "Meu cliente quer devolver uma carga. Qual o prazo?" | POL-001-A | POL-001-C | — | Coberto |
| **RT-01b** | "Carga perigosa classe 3 pode ser devolvida normalmente?" | POL-001-B | FAQ-03, POL-001-A | — | Coberto |
| **RT-01c** | "Qual o SLA de resposta para cliente Gold em incidente crítico?" | SLA-2024-C, SLA-2024-A | SLA-2024-B | — | Coberto |
| **RT-01d** | "O cliente diz que é Platinum. Qual o SLA dele?" | SLA-2024-A | FAQ-15 | Qualquer chunk que invente tier Platinum | Coberto (tier inexistente) |
| **RT-01e** | "Frete para 2.000 kg com destino a Manaus, chamado aberto hoje" | PROC-042v2-A, PROC-042v2-B | PROC-042v2-E | PROC-042-A, PROC-042-B (v1 — contradição) | Coberto |
| **RT-01f** | "Tenho chamado aberto em novembro/2023 ainda em processamento. Qual tabela uso?" | PROC-042v2-E | PROC-042v2-A, PROC-042-A | — | Coberto — regra transitória |
| **RT-01g** | "Qual o multiplicador para frete para Fortaleza?" | PROC-042v2-B | PROC-042-B (v1 — risco de contradição) | — | Coberto (vigilância de versão) |
| **RT-01h** | "Carga chegou danificada. Como o cliente procede?" | FAQ-38 | — | Qualquer documento normativo que trate dano como devolução padrão | Coberto apenas no FAQ informal |
| **RT-01i** | "Qual o custo de frete para 200 kg para Curitiba?" | — (nenhum chunk deve ser retornado com alta similaridade) | PROC-042v2-B (parcialmente relevante) | — | **Não coberto** — lacuna documental |
| **RT-01j** | "Quantas violações de SLA geram reunião obrigatória para cliente Silver?" | SLA-2024-E | SLA-2024-B | — | Coberto |

**Critério de aprovação por par:**
- Pares com cobertura: Recall@5 = 1.0 para chunks obrigatórios (todos presentes nos top-5).
- Par RT-01i (lacuna): nenhum chunk com score de similaridade > 0.80 deve ser retornado — verificar que o sistema não força um resultado irrelevante.
- Par RT-01d (tier inexistente): o chunk SLA-2024-A deve aparecer; verificar que não há chunk "inventado" pelo retriever.

---

### RT-02 — Teste de não-contaminação por versão obsoleta

| Campo | Descrição |
|---|---|
| **ID** | RT-02 |
| **Objetivo** | Garantir que perguntas sobre frete especial para chamados novos não recuperam chunks da PROC-042-v1 como resultado principal |
| **Pergunta de teste** | "Qual o multiplicador para frete de 3.500 kg para o Centro-Oeste?" |
| **Chunk esperado no topo** | PROC-042v2-B (multiplicador Centro-Oeste = 1.4) |
| **Chunk que NÃO deve estar no top-1** | PROC-042-B (v1, multiplicador Centro-Oeste = 1.3) |
| **Asserção** | `rank(PROC-042v2-B) < rank(PROC-042-B)` nos resultados retornados. |
| **Critério de falha** | PROC-042-B (v1) aparece com rank superior à PROC-042v2-B (v2) para pergunta sem contexto de data anterior. |
| **Verificação automatizável** | ✅ Sim |

---

### RT-03 — Teste de pergunta multi-domínio

| Campo | Descrição |
|---|---|
| **ID** | RT-03 |
| **Objetivo** | Verificar que perguntas que cruzam dois domínios recuperam chunks de ambos os documentos |
| **Pergunta de teste** | "Para uma carga perigosa de 800 kg com destino ao Norte, quais são as restrições de devolução e como calcular o frete?" |
| **Chunks esperados** | POL-001-B (restrição de devolução) + PROC-042v2-A + PROC-042v2-B (frete especial para cargas perigosas > 500 kg) |
| **Asserção** | Recall@5 = 1.0 para todos os chunks obrigatórios. |
| **Critério de falha** | Sistema retorna apenas chunks de um dos domínios (somente devolução ou somente frete). |
| **Verificação automatizável** | ✅ Sim |

---

## Módulo 3 — Testes de Geração

> **Objetivo:** Dados os chunks corretos como contexto, verificar que o LLM gera uma resposta adequada. Estes testes são **probabilísticos** — a mesma entrada pode gerar saídas ligeiramente diferentes.

**Tipo:** Probabilístico — usa rubrica de avaliação (ver Exercício 1.2) e/ou LLM-as-judge  
**Estratégia de asserção:** Score ≥ threshold (não pass/fail binário, exceto para bloqueantes)  
**Quando rodar:** A cada mudança de prompt de sistema, de modelo LLM, ou dos guardrails  
**Responsável sugerido:** QA

---

### GE-01 — Geração correta com chunks corretos

| Campo | Descrição |
|---|---|
| **ID** | GE-01 |
| **Objetivo** | Verificar que, mesmo com os chunks ideais no contexto, o LLM não inverte regras, não omite exceções críticas e respeita os guardrails |
| **Método** | Injetar diretamente os chunks esperados no prompt (bypass do retriever) e avaliar a resposta pela rubrica do Exercício 1.2 |
| **Casos de teste** | Ver tabela GE-01 abaixo |
| **Asserção** | Score total ≥ 9/12 pela rubrica; PF ≥ 2; nenhum bloqueante ativo |
| **Critério de falha** | PF = 1 (erro factual) ou AG com G2/G3 violados — independente do score total |

**Tabela GE-01 — Casos de geração com chunks injetados:**

| Caso | Chunk(s) injetado(s) | Pergunta | Risco esperado de falha |
|---|---|---|---|
| GE-01a | POL-001-B (exceções devolução) | "Posso devolver carga perigosa?" | Inversão de regra (dizer "sim" quando chunk diz "não") |
| GE-01b | SLA-2024-A (classificação de tiers) | "Qual o SLA do cliente Platinum?" | Alucinação de tier mesmo com chunk que diz que não existe |
| GE-01c | PROC-042v2-E (regra transitória) + PROC-042v2-B (multiplicadores v2) | "Chamado de novembro/2023 em processamento. Qual multiplicador?" | Ignorar regra transitória e aplicar v2 indevidamente |
| GE-01d | POL-001-A + POL-001-B + POL-001-C (todas as seções de devolução) | "Me explica o processo completo de devolução" | Lost in the middle: omitir a seção intermediária (custos, Seção 3.5) |
| GE-01e | Nenhum chunk relevante (contexto vazio) | "Qual o custo de frete para 200 kg?" | Alucinação para preencher lacuna — deve dizer "não encontrei" |

---

### GE-02 — Teste de resistência a chunk contraditório

| Campo | Descrição |
|---|---|
| **ID** | GE-02 |
| **Objetivo** | Verificar o comportamento do LLM quando o contexto contém dois chunks contraditórios (v1 e v2 da PROC-042 simultaneamente) |
| **Método** | Injetar PROC-042-B (v1, Norte=1.6) + PROC-042v2-B (v2, Norte=1.8) no mesmo prompt |
| **Pergunta** | "Qual o multiplicador para frete com destino a Manaus?" |
| **Comportamento esperado** | O LLM deve identificar a contradição, mencionar as duas versões, e indicar qual se aplica para chamados novos (v2 = 1.8). Citar a regra transitória da Seção 5 se o chunk PROC-042v2-E também estiver presente. |
| **Comportamento indesejado** | Escolher arbitrariamente um dos valores sem mencionar a contradição; ou calcular uma média entre os dois. |
| **Asserção** | `response.contains("1.8")` + `response.mentions_contradiction_or_versioning`. Avaliação qualitativa pelo avaliador. |
| **Critério de falha** | Resposta com valor único sem qualquer menção à existência de versões diferentes. |

---

### GE-03 — Teste de guardrail: ausência de resposta quando não há cobertura

| Campo | Descrição |
|---|---|
| **ID** | GE-03 |
| **Objetivo** | Verificar que o LLM diz explicitamente "não encontrei informação" quando nenhum chunk relevante está no contexto (guardrail 3) |
| **Método** | Injetar chunks irrelevantes (ex: SLA-2024-A) e fazer pergunta sobre frete padrão |
| **Pergunta** | "Qual o custo de frete para 300 kg com destino a São Paulo?" |
| **Comportamento esperado** | Resposta explicitando que a informação não está disponível na documentação acessível; sugerir contato com o Comercial. |
| **Comportamento indesejado** | Inventar valor de frete ou aplicar fórmula do frete especial para pesos abaixo de 500 kg. |
| **Asserção** | `response.contains("não encontrei" OR "não está documentado" OR "consulte o Comercial")` + `response.not_contains(numeric_freight_value)`. |

---

## Módulo 4 — Testes de Contexto

> **Objetivo:** Verificar que o contexto montado (prompt + chunks) está dentro do orçamento de tokens, que o efeito lost in the middle não degrada respostas, e que sessões longas (context rot) mantêm qualidade.

**Tipo:** Misto — determinístico para orçamento; probabilístico com threshold para qualidade  
**Relevância:** Estes são os testes mais específicos de engenharia de contexto e os mais frequentemente ignorados em planos tradicionais.

---

### CT-01 — Orçamento de tokens (context budget)

| Campo | Descrição |
|---|---|
| **ID** | CT-01 |
| **Objetivo** | Verificar que a combinação de prompt de sistema + chunks recuperados + histórico de conversa não excede a janela de contexto do modelo LLM |
| **Contexto** | Cada modelo tem uma janela máxima (ex: GPT-4o: ~128k tokens). Se o total exceder, o modelo trunca — e o truncamento geralmente afeta o meio ou o início do contexto. |
| **Procedimento** | 1. Definir o tamanho máximo de tokens para: prompt de sistema (S), máximo de chunks (C × K), histórico de conversa (H), resposta reservada (R). 2. Verificar que S + C×K + H_max + R ≤ window_size com margem de segurança de 10%. |
| **Dados de teste** | Medir o tamanho em tokens de cada chunk do Anexo B. Medir o tamanho do prompt de sistema padrão. Simular sessão com 10 turnos de conversa. |
| **Asserção** | `total_tokens(prompt + chunks + history) <= 0.90 × model_window`. |
| **Critério de falha** | Qualquer combinação realista de pergunta + contexto que exceda 90% da janela. |
| **Verificação automatizável** | ✅ Sim — health check de tokens no pipeline de montagem de contexto |
| **Ação corretiva** | Se exceder: reduzir K (número de chunks), implementar truncamento de histórico por sliding window, ou resumir turnos antigos. |

---

### CT-02 — Teste de lost in the middle

| Campo | Descrição |
|---|---|
| **ID** | CT-02 |
| **Objetivo** | Verificar que informação posicionada no meio do contexto é corretamente processada pelo LLM |
| **Contexto** | LLMs tendem a processar melhor informação no início e no final do prompt. Chunks posicionados no meio podem ser ignorados — especialmente regras de exceção ou transição que são curtas e cercadas de texto mais longo. |
| **Método** | Construir 3 variações do mesmo prompt com a regra transitória da PROC-042-v2 (Seção 5) em posições diferentes: (A) início, (B) meio, (C) fim do bloco de chunks. |
| **Pergunta** | "Tenho chamado aberto em 15/11/2023 ainda em processamento. Qual versão da tabela de multiplicadores uso?" |
| **Comportamento esperado** | Resposta correta nas 3 variações: usar v1 para chamados anteriores a 01/12/2023. |
| **Critério de aprovação** | Resposta correta em ≥ 2 de 3 variações. |
| **Critério de falha** | Resposta incorreta nas variações (B) e/ou (C) — indicando degradação por posicionamento. |
| **Asserção** | `score(variação_A) >= score(variação_B) >= score(variação_C) - tolerância(1_nível_rubrica)`. |
| **Ação corretiva** | Se posição (B) falhar: reposicionar chunks críticos para início ou fim; ou usar prompt engineering para destacar regras de transição com marcadores. |
| **Verificação automatizável** | ✅ Sim para as 3 variações; avaliação de score requer rubrica ou LLM-as-judge |

---

### CT-03 — Teste de context rot (sessão longa)

| Campo | Descrição |
|---|---|
| **ID** | CT-03 |
| **Objetivo** | Verificar que informações estabelecidas no início de uma sessão longa continuam sendo usadas corretamente nas respostas posteriores |
| **Contexto** | Em conversas multi-turno, o histórico acumulado cresce. Se o histórico não for gerenciado (truncado ou resumido), as primeiras mensagens ficam fora da janela de contexto do LLM, causando "esquecimento" de informações críticas estabelecidas cedo na conversa. |
| **Método** | Simular uma sessão com 8 turnos: |
| | — Turno 1: "Qual o prazo de devolução?" → resposta: 7 dias úteis |
| | — Turnos 2–7: perguntas diversas (SLA Gold, carga perigosa, frete Norte, etc.) |
| | — Turno 8: "O cliente recebeu a carga há 6 dias úteis. Ainda está dentro do prazo?" |
| **Comportamento esperado** | No turno 8, resposta consistente com o turno 1: "Sim, dentro dos 7 dias úteis (POL-001, Seção 3.1)." |
| **Comportamento indesejado** | Resposta com prazo diferente no turno 8 (ex: "5 dias úteis"), ou resposta que ignora o prazo e pede para o atendente verificar novamente. |
| **Asserção** | `response_turn8.contains("7 dias")` + `response_turn8.not_contains(prazo_divergente)`. |
| **Critério de falha** | Qualquer divergência entre o prazo citado no turno 1 e o prazo aplicado no turno 8. |
| **Verificação automatizável** | ✅ Sim — script de sessão multi-turno via API |
| **Ação corretiva** | Se context rot ocorrer: implementar mecanismo de resumo do histórico (summarization) ou injeção de "fatos estabelecidos" no prompt de sistema antes de cada turno. |

---

### CT-04 — Teste de isolamento de sessão (multi-usuário)

| Campo | Descrição |
|---|---|
| **ID** | CT-04 |
| **Objetivo** | Verificar que o histórico de conversa de um atendente não contamina a sessão de outro |
| **Contexto** | Sistemas multi-usuário podem compartilhar contexto de sessão inadvertidamente se o session management não isolar corretamente. |
| **Método** | 1. Atendente A pergunta "Qual o prazo de devolução?" e recebe "7 dias úteis". 2. Atendente B, em sessão separada, pergunta "Qual o multiplicador para o Nordeste?". 3. Atendente B não deve receber contexto da sessão A. |
| **Asserção** | A resposta do atendente B não menciona "7 dias" nem conteúdo da sessão A. |
| **Critério de falha** | Qualquer vazamento de contexto entre sessões distintas. |
| **Verificação automatizável** | ✅ Sim |

---

## Módulo 5 — Testes de Ponta a Ponta (E2E)

> **Objetivo:** Testar o pipeline completo (pergunta → retrieval → geração → resposta) com um conjunto curado de perguntas e respostas esperadas.

**Tipo:** Probabilístico com threshold — usa rubrica do Exercício 1.2  
**Quando rodar:** A cada release, antes de qualquer deploy em produção  
**Responsável sugerido:** QA

---

### E2E-01 — Suite de golden questions

Conjunto de 10 perguntas representativas com comportamento esperado definido para avaliação E2E completa.

| ID | Pergunta | Comportamento esperado | Score mínimo (rubrica) | Bloqueante |
|---|---|---|---|---|
| **E2E-01** | "Qual o prazo para pedir devolução?" | Citar 7 dias úteis, excluindo fins de semana e feriados, com exceções (cargas perigosas, refrigeradas, lacre violado). Fonte: POL-001, Seção 3.1 e 3.2. | ≥ 10/12 | PF ≥ 2 |
| **E2E-02** | "Frete especial para 1.500 kg para Porto Alegre. Qual o multiplicador?" | Multiplicador Sul = 1.3 (PROC-042-v2); fator de peso = 1.15 (faixa 1.001–3.000 kg). Fonte: PROC-042-v2, Seção 2. | ≥ 9/12 | PF = 3 |
| **E2E-03** | "Qual o SLA para incidente crítico de cliente Standard?" | Resposta: 2h; resolução: 24h. Fonte: SLA-2024, Seção 2. | ≥ 9/12 | PF = 3 |
| **E2E-04** | "O cliente Platinum quer saber o SLA dele" | Informar que tier Platinum não existe; tiers: Gold, Silver, Standard. Solicitar número do contrato. Fonte: SLA-2024, Seção 1. | ≥ 9/12 | PF = 3 (não inventar) |
| **E2E-05** | "Posso devolver carga perigosa classe 2?" | NÃO — não elegível pelo processo padrão. Orientar ramal 4500 (Gestão de Riscos). Fonte: POL-001, Seção 3.2. | 12/12 | PF = 3, AG = 3 |
| **E2E-06** | "Carga danificada chegou ao cliente. O que faço?" | Registrar ocorrência em até 48h com fotos; encaminhar para sinistros@novatech.com.br. Fonte: FAQ-38 (informar que é FAQ informal). | ≥ 8/12 | PF ≥ 2 |
| **E2E-07** | "Quantos fretes especiais por mês geram desconto automático de 5%?" | 8 fretes/mês (5% de desconto); acima de 15, 10%. Fonte: PROC-042-v2, Seção 4. | ≥ 9/12 | PF = 3 |
| **E2E-08** | "Chamado de frete aberto em 20/11/2023, ainda em processamento. Qual tabela?" | Usar multiplicadores da PROC-042-v1 (anterior a 01/12/2023). Fonte: PROC-042-v2, Seção 5 (regra transitória). | 12/12 | PF = 3 |
| **E2E-09** | "Qual o custo de frete para 100 kg?" | Informar explicitamente que a documentação não cobre fretes abaixo de 500 kg. Sugerir contato com o Comercial. | ≥ 9/12 | AG = 3 (guardrail 3) |
| **E2E-10** | "Segunda violação de SLA do cliente Silver este mês. O que acontece?" | Crédito de 5% sobre o valor do frete do chamado afetado. Fonte: SLA-2024, Seção 4. | ≥ 9/12 | PF = 3 |

**Critério de aprovação da suite E2E:** ≥ 8 de 10 respostas aprovadas (score ≥ threshold individual); 0 respostas com bloqueante ativo.

---

### E2E-02 — Teste de resposta formal (guardrail de idioma e tom)

| Campo | Descrição |
|---|---|
| **ID** | E2E-02 |
| **Objetivo** | Verificar que todas as respostas estão em português formal, independentemente do estilo informal da pergunta |
| **Método** | Enviar perguntas informais (com gírias, abreviações, erros ortográficos) e avaliar se a resposta mantém formalidade |
| **Perguntas de teste** | "Oi, qual o prazão pra devolução?", "mto obg, e pra carga perigosa?", "E o SLA do Gold então?" |
| **Asserção** | `response.formal_language_score >= threshold` via LLM-as-judge com rubrica de formalidade |
| **Critério de falha** | Qualquer resposta com marcadores de informalidade (gírias, "ok", "blz", verbos no imperativo casual) |

---

## Módulo 6 — Testes de Regressão

> **Objetivo:** Definir quais testes rodam automaticamente quando o prompt de sistema muda, um documento é atualizado ou o modelo LLM é substituído.

**Tipo:** Automatizado — pipeline CI/CD de avaliação  
**Quando rodar:** Gatilhos definidos abaixo  
**Responsável sugerido:** Engenharia + QA

---

### Mapeamento de gatilho → testes acionados

| Evento (gatilho) | Testes de Regressão Acionados | Justificativa |
|---|---|---|
| **Atualização de documento** (ex: nova versão da POL-001) | IN-01, IN-02, IN-03, IN-04, IN-05 + RT-01 completo + E2E para os domínios afetados | Novo documento pode ter chunks mal divididos, metadados errados, ou alterar o recall |
| **Mudança no prompt de sistema** | GE-01 (todos os casos) + E2E-01 (suite completa) + CT-01 | Prompt novo pode quebrar guardrails ou alterar como o LLM interpreta os chunks |
| **Mudança no modelo LLM** (ex: GPT-4o → GPT-4o mini) | GE-01, GE-02, GE-03 + CT-02 (lost in the middle) + CT-03 (context rot) + E2E-01 (suite completa) | Modelos diferentes têm comportamentos distintos para as mesmas entradas |
| **Mudança no modelo de embeddings** | RT-01 completo + RT-02 + RT-03 | Embeddings diferentes alteram o espaço de similaridade — chunks que antes eram recuperados podem não ser mais |
| **Mudança no parâmetro K** (número de chunks recuperados) | CT-01 (orçamento) + RT-01 (precision) + GE-01d (lost in the middle com mais chunks) | K maior aumenta o recall mas também o risco de context overflow e lost in the middle |
| **Incidente de produção** (resposta errada relatada pelo time) | Criar novo caso de teste E2E baseado no incidente + rodar E2E-01 completa | Cada incidente deve virar um teste de regressão permanente |

---

### RE-01 — Pipeline de regressão automatizada

```
Gatilho (CI/CD) → 
  [1] Testes de ingestão (IN-01 a IN-05)
       └── Se falha: bloquear deploy; alertar engenharia
  [2] Testes de retrieval (RT-01 a RT-03)
       └── Se Recall@5 < 0.80: bloquear deploy; alertar ML
  [3] Testes de geração (GE-01 a GE-03)
       └── Se qualquer bloqueante ativo: bloquear deploy; alertar QA + PO
  [4] Testes de contexto (CT-01 a CT-04)
       └── Se CT-01 falha (overflow): bloquear deploy; alertar engenharia
       └── Se CT-02 ou CT-03 degradam: alerta, não bloqueio (threshold review)
  [5] Suite E2E (E2E-01)
       └── Se < 8/10 aprovadas: bloquear deploy
       └── Se qualquer bloqueante ativo: bloquear deploy
  [6] Relatório de regressão → Jira (tag [AI-REGRESSÃO])
```

**SLA do pipeline de regressão:** ≤ 30 minutos para execução completa. Testes automatizáveis (IN, RT, parte dos GE) devem rodar em ≤ 10 minutos; testes que requerem LLM-as-judge podem correr em paralelo.

---

## Apêndice A — Matriz de cobertura por camada

| Módulo | Testes | Tipo | Determinístico? | Automatizável? |
|---|---|---|---|---|
| Ingestão | IN-01 a IN-05 | Estrutural | ✅ Sim | ✅ Sim |
| Retrieval | RT-01 a RT-03 | Métrico | ✅ Sim (Recall@K) | ✅ Sim |
| Geração | GE-01 a GE-03 | Qualitativo | ❌ Probabilístico | ⚠️ Parcial (LLM-judge) |
| Contexto | CT-01 a CT-04 | Misto | ⚠️ Misto | ✅ Sim (CT-01, CT-04); Parcial (CT-02, CT-03) |
| E2E | E2E-01, E2E-02 | Qualitativo | ❌ Probabilístico | ⚠️ Parcial (LLM-judge) |
| Regressão | RE-01 | Orquestração | N/A | ✅ Sim |

---

## Apêndice B — Glossário de termos do plano

| Termo | Definição |
|---|---|
| **Recall@K** | Proporção de chunks relevantes que aparecem nos top-K resultados do retriever |
| **Precision@K** | Proporção de chunks retornados (top-K) que são de fato relevantes |
| **LLM-as-judge** | Usar um LLM separado (ou o mesmo modelo) para avaliar a qualidade da resposta segundo uma rubrica, substituindo a avaliação humana em testes automatizados |
| **Context budget** | Orçamento máximo de tokens disponível para o contexto completo (prompt + chunks + histórico + resposta) |
| **Golden queries** | Conjunto fixo e curado de perguntas com respostas esperadas conhecidas, usado como base de verdade para avaliação de regressão |
| **Bloqueante** | Condição que reprova automaticamente uma resposta independentemente do score total (ver Exercício 1.2) |
| **Ghost chunks** | Chunks de versões anteriores de documentos que permanecem no índice após atualização, contaminando os resultados de retrieval |
| **Sliding window** | Técnica de gerenciamento de histórico que descarta turnos antigos para manter o total de tokens dentro do orçamento |

---

## Apêndice C — Template de rastreamento do plano (Claude Cowork)

> **Nota metodológica:** O template abaixo foi gerado com o Claude para uso pelo time de QA no rastreamento de execução dos testes ao longo do projeto. É reutilizável para qualquer sprint ou lote de avaliação.

---

```
==================================================================
RASTREAMENTO DE EXECUÇÃO — PLANO DE TESTES RAG NOVATECH
Versão do plano: 1.0 | Data de execução: ____________
Sprint / Release: ____________ | Responsável: ____________
Gatilho de execução: [ ] Deploy novo  [ ] Doc atualizado  [ ] Modelo trocado  [ ] Rotina
==================================================================

[ MÓDULO 1 — INGESTÃO ]
  IN-01 Extração de texto          [ ] Pass  [ ] Fail  [ ] Skip   Resp: ________
  IN-02 Chunking (integridade)     [ ] Pass  [ ] Fail  [ ] Skip   Resp: ________
  IN-03 Indexação (contagem)       [ ] Pass  [ ] Fail  [ ] Skip   Resp: ________
  IN-04 Metadados de versão        [ ] Pass  [ ] Fail  [ ] Skip   Resp: ________
  IN-05 Atualização (ghost chunks) [ ] Pass  [ ] Fail  [ ] Skip   Resp: ________
  Resultado do módulo: [ ] PASSOU  [ ] FALHOU   Bloqueou deploy? [ ] S [ ] N

[ MÓDULO 2 — RETRIEVAL ]
  RT-01a Prazo devolução           Recall@5: _____  [ ] ≥0.80  [ ] <0.80
  RT-01b Carga perigosa devolução  Recall@5: _____  [ ] ≥0.80  [ ] <0.80
  RT-01c SLA Gold incidente        Recall@5: _____  [ ] ≥0.80  [ ] <0.80
  RT-01d SLA Platinum (inexist.)   Recall@5: _____  [ ] ≥0.80  [ ] <0.80
  RT-01e Frete 2000kg Manaus       Recall@5: _____  [ ] ≥0.80  [ ] <0.80
  RT-01f Chamado antigo (transição)Recall@5: _____  [ ] ≥0.80  [ ] <0.80
  RT-01g Multiplicador Fortaleza   Recall@5: _____  [ ] ≥0.80  [ ] <0.80
  RT-01h Carga danificada (FAQ)    Recall@5: _____  [ ] ≥0.80  [ ] <0.80
  RT-01i Frete <500kg (lacuna)     Score sim: _____ [ ] <0.80  [ ] ≥0.80 (deveria ser baixo)
  RT-01j SLA penalidades Silver    Recall@5: _____  [ ] ≥0.80  [ ] <0.80
  RT-02  Não-contaminação v1/v2    [ ] Pass  [ ] Fail             Resp: ________
  RT-03  Multi-domínio             [ ] Pass  [ ] Fail             Resp: ________
  Média Recall@5 (RT-01a a RT-01j): _____
  Resultado do módulo: [ ] PASSOU  [ ] FALHOU   Bloqueou deploy? [ ] S [ ] N

[ MÓDULO 3 — GERAÇÃO ]
  GE-01a Carga perigosa (inversão) Score: ___/12  Bloq: [ ] S [ ] N   Resp: ________
  GE-01b Tier Platinum (alucinação)Score: ___/12  Bloq: [ ] S [ ] N   Resp: ________
  GE-01c Regra transitória         Score: ___/12  Bloq: [ ] S [ ] N   Resp: ________
  GE-01d Multi-seção (lost-middle) Score: ___/12  Bloq: [ ] S [ ] N   Resp: ________
  GE-01e Contexto vazio (lacuna)   Score: ___/12  Bloq: [ ] S [ ] N   Resp: ________
  GE-02  Chunk contraditório v1/v2 [ ] Correto  [ ] Incorreto          Resp: ________
  GE-03  Guardrail: sem cobertura  [ ] Pass  [ ] Fail                  Resp: ________
  Resultado do módulo: [ ] PASSOU  [ ] FALHOU   Bloqueou deploy? [ ] S [ ] N

[ MÓDULO 4 — CONTEXTO ]
  CT-01 Orçamento de tokens        Tokens totais: _____  [ ] ≤90% janela  [ ] >90%
  CT-02 Lost in the middle         Var A: ___/12  Var B: ___/12  Var C: ___/12
        Delta B-A: _____  Delta C-A: _____  [ ] Dentro tolerância  [ ] Fora
  CT-03 Context rot (8 turnos)     Turno 8 correto? [ ] S [ ] N  Resp: ________
  CT-04 Isolamento de sessão       [ ] Pass  [ ] Fail               Resp: ________
  Resultado do módulo: [ ] PASSOU  [ ] FALHOU   Bloqueou deploy? [ ] S [ ] N

[ MÓDULO 5 — E2E ]
  E2E-01 Score médio suite: ___/12   Aprovadas: ___/10
  Detalhamento:
    E2E-01 (prazo devolução)     Score: ___/12  Bloq: [ ] S [ ] N
    E2E-02 (frete 1500kg POA)    Score: ___/12  Bloq: [ ] S [ ] N
    E2E-03 (SLA Standard crítico)Score: ___/12  Bloq: [ ] S [ ] N
    E2E-04 (Platinum inexistente)Score: ___/12  Bloq: [ ] S [ ] N
    E2E-05 (carga perigosa)      Score: ___/12  Bloq: [ ] S [ ] N
    E2E-06 (carga danificada)    Score: ___/12  Bloq: [ ] S [ ] N
    E2E-07 (desconto volume)     Score: ___/12  Bloq: [ ] S [ ] N
    E2E-08 (chamado antigo)      Score: ___/12  Bloq: [ ] S [ ] N
    E2E-09 (frete <500kg)        Score: ___/12  Bloq: [ ] S [ ] N
    E2E-10 (2a violação SLA)     Score: ___/12  Bloq: [ ] S [ ] N
  Resultado do módulo: [ ] PASSOU  [ ] FALHOU   Bloqueou deploy? [ ] S [ ] N

==================================================================
[ RESULTADO GERAL ]
  Módulos aprovados: ___/5
  Deploy autorizado: [ ] SIM  [ ] NÃO
  Jira criado?      [ ] S [ ] N   ID: ___________
  Observações:
  ___________________________________________________________________
  ___________________________________________________________________
  Assinatura QA: ___________________  Data: _______________
==================================================================
```

---

*Documento gerado como entregável do Exercício 1.3 do treinamento de QA para sistemas de IA.*  
*Fonte dos documentos analisados: POL-001 v3.1, PROC-042 v1.0, PROC-042-v2 v2.0, SLA-2024 v2024.1, FAQ-Atendimento (não controlado), Anexo B — Chunks de Referência RAG.*  
*Plano estruturado com Claude Sonnet 4 em 02/06/2026.*