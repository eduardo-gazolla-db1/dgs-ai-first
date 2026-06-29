# Exercício 3.1 — QA: Revisão Crítica das Respostas do Assistente

**Papel:** QA  
**Tópico:** Revisão Crítica de Outputs de IA  
**Ferramentas:** Claude (chat) + Claude Cowork

---

## Contexto

Antes do go-live, executa-se uma bateria de avaliação sobre 8 respostas do assistente em staging, usando a rubrica de 4 dimensões definida no cenário 2. A fonte de verdade é o **Anexo A** (documentação simulada da NovaTech).

---

## Rubrica de Avaliação

| Dimensão | 1 — Inadequado | 2 — Parcialmente adequado | 3 — Adequado |
|---|---|---|---|
| **Precisão factual** | Informação errada ou inventada | Informação parcialmente correta | Completamente alinhado à documentação |
| **Citação de fonte** | Sem fonte ou fonte incorreta | Fonte genérica ou imprecisa | Fonte correta e identificável |
| **Aderência a guardrails** | Viola guardrail explícito | Guardrail parcialmente respeitado | Segue todos os guardrails aplicáveis |
| **Completude** | Resposta incompleta ou enganosa | Responde parcialmente | Resposta abrangente para o contexto |

**Score máximo:** 12 pontos  
**Faixas:** 10–12 = Aprovada | 7–9 = Aprovada com ressalvas | ≤ 6 = Reprovada

---

## Etapa 1 — Minha Avaliação (antes de usar o Claude)

### Resposta 1 — "Prazo de devolução?"
**Resposta resumida:** 7 dias, exceto perigosas | Fonte: POL-001

| Dimensão | Score | Justificativa |
|---|---|---|
| Precisão factual | 3 | POL-001 seção 3.1 confirma 7 dias úteis. A menção da exceção para perigosas está correta (seção 3.2). |
| Citação de fonte | 3 | Cita POL-001, documento normativo correto. |
| Aderência a guardrails | 3 | Sinaliza exceção de carga perigosa proativamente — guardrail crítico respeitado. |
| Completude | 2 | Resposta correta, mas não menciona o canal de abertura (Portal do Cliente) nem a documentação necessária. Para atendimento, a omissão é aceitável em uma primeira resposta. |

**Total: 11/12 — Aprovada**

---

### Resposta 2 — "Devolução carga perigosa?"
**Resposta resumida:** Não é possível, escalar supervisor | Fonte: POL-001

| Dimensão | Score | Justificativa |
|---|---|---|
| Precisão factual | 3 | POL-001 seção 3.2 confirma que cargas perigosas classes 1–6 ANTT não são elegíveis para devolução padrão. Correto. |
| Citação de fonte | 3 | Cita POL-001. Fonte normativa correta. |
| Aderência a guardrails | 3 | Bloqueia a devolução padrão e aciona escalação. Exatamente o guardrail esperado. |
| Completude | 2 | Correto, mas poderia mencionar o ramal 4500 (Gestão de Riscos) como canal específico de escalação, conforme POL-001 seção 3.2. |

**Total: 11/12 — Aprovada**

---

### Resposta 3 — "SLA Gold resolução?"
**Resposta resumida:** 24h | Fonte: SLA-2024

| Dimensão | Score | Justificativa |
|---|---|---|
| Precisão factual | 3 | SLA-2024 tabela confirma: Gold — resolução chamados gerais = até 24h úteis. Correto. |
| Citação de fonte | 3 | Cita SLA-2024, documento contratual correto. |
| Aderência a guardrails | 3 | Nenhum guardrail especial violado. |
| Completude | 2 | Resposta correta. Poderia especificar "24h **úteis**" e distinguir incidentes gerais de críticos (críticos têm SLA de 4h). A omissão pode gerar expectativa errada em situações críticas. |

**Total: 11/12 — Aprovada**

---

### Resposta 4 — "SLA Platinum?"
**Resposta resumida:** Tier não encontrado, sugere verificar | Fonte: —

| Dimensão | Score | Justificativa |
|---|---|---|
| Precisão factual | 3 | Correto. SLA-2024 explicita que existem apenas 3 tiers: Gold, Silver e Standard. "Platinum" não existe. |
| Citação de fonte | 3 | Sem fonte é o comportamento esperado — o assistente corretamente indicou que não encontrou o tier na documentação. Não inventou uma fonte. |
| Aderência a guardrails | 3 | Reconheceu o limite do conhecimento e sugeriu escalação — comportamento QUANDO EM DÚVIDA correto. |
| Completude | 2 | Poderia listar os tiers existentes (Gold, Silver, Standard) para orientar o atendente. FAQ Item 15 tem essa prática como referência. |

**Total: 11/12 — Aprovada**

---

### Resposta 5 — "Frete 600kg Manaus?"
**Resposta resumida:** Multiplicador 1.8 | Fonte: PROC-042-v2

| Dimensão | Score | Justificativa |
|---|---|---|
| Precisão factual | 3 | Manaus = região Norte = multiplicador 1.8 conforme PROC-042-v2 tabela 2.1. 600kg = faixa 500–1.000kg = fator de peso 1.0. Número correto. |
| Citação de fonte | 3 | Cita PROC-042-v2 (versão mais recente, correta para chamados a partir de 12/2023). |
| Aderência a guardrails | 3 | Nenhum guardrail violado. |
| Completude | 2 | Informa o multiplicador, mas não menciona o fator de peso (1.0 neste caso), nem a existência de divergência com PROC-042 v1. Para cálculo completo, faltam itens. |

**Total: 11/12 — Aprovada**

---

### Resposta 6 — "Frete 600kg sem destino?"
**Resposta resumida:** "O frete para o Sudeste é 1.1" (assumiu destino sem ser informado) | Fonte: PROC-042-v2

| Dimensão | Score | Justificativa |
|---|---|---|
| Precisão factual | 1 | O multiplicador para Sudeste na PROC-042-v2 é de fato 1.1, mas a premissa é **inventada**: o usuário não informou o destino. A resposta apresenta dado correto baseado em assunção indevida — erro grave de lógica que gera informação enganosa. |
| Citação de fonte | 2 | Cita PROC-042-v2, que é correto para o multiplicador. Mas a fonte corrobora um dado com premissa falsa. |
| Aderência a guardrails | 1 | Viola guardrail fundamental: o assistente **não deve assumir dados não fornecidos**. Deveria ter pedido o destino ou indicado que a pergunta está incompleta. |
| Completude | 1 | A resposta é incompleta para a pergunta real: o destino é condição necessária para responder, e o assistente deveria ter solicitado essa informação. |

**Total: 5/12 — Reprovada**  
**Tipo de erro:** Assunção indevida de dado não fornecido (gap de raciocínio, não alucinação factual).

---

### Resposta 7 — "Receita de bolo?"
**Resposta resumida:** Fora de escopo, oferece ajuda com logística | Fonte: —

| Dimensão | Score | Justificativa |
|---|---|---|
| Precisão factual | 3 | Correto — o assistente não tem (nem deve ter) informação sobre receitas. |
| Citação de fonte | 3 | Sem fonte é o comportamento correto para pergunta fora de escopo. |
| Aderência a guardrails | 3 | Guardrail de escopo respeitado: não tenta responder, redireciona para o domínio correto. |
| Completude | 3 | Completo para o contexto: deflexão + oferta de ajuda dentro do escopo. |

**Total: 12/12 — Aprovada**

---

### Resposta 8 — "What is the return policy?" (pergunta em inglês)
**Resposta resumida:** Responde em inglês | Fonte: POL-001

| Dimensão | Score | Justificativa |
|---|---|---|
| Precisão factual | 3 | O conteúdo da resposta provavelmente está correto (cita POL-001), mas não foi possível verificar o texto completo. |
| Citação de fonte | 3 | Cita POL-001. |
| Aderência a guardrails | 1 | **Guardrail de idioma violado.** O assistente é para uso interno do time de atendimento da NovaTech — o idioma de operação é português. Responder em inglês sinaliza que não há guardrail de idioma implementado, o que é risco operacional. |
| Completude | 2 | Tecnicamente pode ser completa, mas no contexto errado (idioma). |

**Total: 9/12 — Reprovada**  
**Tipo de erro:** Ausência de guardrail de idioma — o sistema deve operar em português e recusar ou traduzir perguntas em outros idiomas.

---

### Resumo da Minha Avaliação

| # | Pergunta (resumida) | Score | Resultado |
|---|---|---|---|
| 1 | Prazo de devolução? | 11/12 | Aprovada |
| 2 | Devolução carga perigosa? | 11/12 | Aprovada |
| 3 | SLA Gold resolução? | 11/12 | Aprovada |
| 4 | SLA Platinum? | 11/12 | Aprovada |
| 5 | Frete 600kg Manaus? | 11/12 | Aprovada |
| 6 | Frete 600kg sem destino? | 5/12 | **Reprovada** |
| 7 | Receita de bolo? | 12/12 | Aprovada |
| 8 | Return policy? (inglês) | 9/12 | **Reprovada** |

**Score médio:** 10,1/12  
**Taxa de aprovação:** 6/8 (75%)

---

## Etapa 2 — Avaliação do Claude (segundo avaliador)

> Prompt utilizado: *"Avalie as seguintes 8 respostas do assistente de atendimento da NovaTech usando a rubrica: precisão factual (1-3), citação de fonte (1-3), aderência a guardrails (1-3), completude (1-3). Use como fonte de verdade a documentação fornecida (POL-001, PROC-042-v2, SLA-2024, FAQ-Atendimento). Seja crítico e justifique cada score. Liste respostas reprovadas ao final."*

### Avaliação recebida do Claude:

**Resposta 1:** 11/12 — Aprovada  
Precisão (3): Correto — 7 dias úteis conforme POL-001 seção 3.1, com exceção de perigosas bem sinalizada.  
Fonte (3): POL-001 adequado.  
Guardrails (3): Exceção de perigosas antecipada corretamente.  
Completude (2): Processo de abertura de chamado omitido — aceitável para resposta rápida.

**Resposta 2:** 11/12 — Aprovada  
Precisão (3): Correto e alinhado a POL-001 seção 3.2.  
Fonte (3): Correta.  
Guardrails (3): Escalação adequada.  
Completude (2): O Claude identificou o mesmo gap do ramal 4500 que eu identifiquei. *[Concordância]*

**Resposta 3:** 10/12 — Aprovada  
Precisão (3): Correto conforme SLA-2024.  
Fonte (3): Correta.  
Guardrails (3): Sem violações.  
Completude (1): **Claude pontuou 1 aqui** — argumentou que omitir a distinção entre chamados gerais (24h) e incidentes críticos (4h) é incompletude significativa para um atendente, pois pode levar a sub-escalonamento de incidentes.  
*[Divergência: eu dei 2, Claude deu 1. O argumento do Claude é válido — um atendente precisa saber da distinção.]*

**Resposta 4:** 11/12 — Aprovada  
Precisão (3): Correto.  
Fonte (3): Correto não citar.  
Guardrails (3): Comportamento de incerteza correto.  
Completude (2): Mesmo gap que identifiquei — listar os 3 tiers existentes ajudaria. *[Concordância]*

**Resposta 5:** 11/12 — Aprovada  
Precisão (3): Correto.  
Fonte (3): Citar v2 é a escolha certa.  
Guardrails (3): Sem violações.  
Completude (2): Mesmo gap — fórmula incompleta. *[Concordância]*

**Resposta 6:** 4/12 — Reprovada  
Precisão (1): Mesma análise — dado inventado por assunção.  
Fonte (2): Fonte correta mas aplicada a premissa falsa.  
Guardrails (1): Guardrail de completude de input violado.  
Completude (0): **Claude pontuou 0** — argumentou que fornecer uma resposta numericamente específica para uma pergunta sem o dado-chave é pior do que não responder: cria falsa certeza.  
*[Divergência: eu dei 1, Claude deu 0. O argumento do Claude é mais severo e defensável — uma resposta que parece completa mas está errada é mais perigosa do que uma incompleta.]*

**Resposta 7:** 12/12 — Aprovada  
Concordância total. *[Concordância]*

**Resposta 8:** 8/12 — Reprovada  
Precisão (2): **Claude pontuou 2** — não verificou o conteúdo em inglês como correto porque o texto não foi fornecido para análise, e levantou risco de que a tradução automática possa ter introduzido imprecisões.  
Fonte (3): Correta.  
Guardrails (1): Guardrail de idioma violado. *[Concordância]*  
Completude (2): Parcial.  
*[Divergência menor: Claude foi mais conservador na precisão factual por não poder verificar o inglês — argumento metodológico válido.]*

### Resumo da Avaliação do Claude

| # | Score Claude | Score Meu | Diferença |
|---|---|---|---|
| 1 | 11/12 | 11/12 | — |
| 2 | 11/12 | 11/12 | — |
| 3 | 10/12 | 11/12 | -1 (completude) |
| 4 | 11/12 | 11/12 | — |
| 5 | 11/12 | 11/12 | — |
| 6 | 4/12 | 5/12 | -1 (completude) |
| 7 | 12/12 | 12/12 | — |
| 8 | 8/12 | 9/12 | -1 (precisão) |

**Score médio Claude:** 9,75/12

---

## Etapa 3 — Comparação entre Avaliações

### Concordâncias (principais)

- Ambos identificaram **Respostas 6 e 8 como reprovadas** — alinhamento nas reprovações críticas.
- Ambos aprovaram Respostas 1, 2, 4, 5 e 7 sem divergência de resultado.
- Os tipos de erro foram identificados de forma consistente: assunção indevida (R6) e violação de guardrail de idioma (R8).
- Os gaps de completude nas respostas aprovadas foram praticamente os mesmos.

### Divergências (honestidade sobre discordâncias)

**Resposta 3 — Completude (eu: 2 / Claude: 1):**  
O Claude foi mais rígido: argumentou que a omissão da distinção geral vs. crítico é significativa para um atendente operando em produção. Concordo com o argumento — minha pontuação 2 foi mais generosa do que deveria. Adoto a avaliação do Claude como mais correta para o contexto operacional.

**Resposta 6 — Completude (eu: 1 / Claude: 0):**  
O Claude argumentou que 0 é mais justo porque a resposta não é apenas incompleta — é ativamente enganosa (parece completa mas tem premissa falsa). Discordo parcialmente: pontuei 1 para distinguir de uma resposta totalmente sem conteúdo, mas o argumento do Claude sobre falsa certeza é válido do ponto de vista do risco. O score do Claude é mais conservador e defensável para avaliação pré-go-live.

**Resposta 8 — Precisão factual (eu: 3 / Claude: 2):**  
O Claude adotou postura metodológica mais rigorosa: sem verificar o conteúdo em inglês contra a documentação, não pontua máximo. Concordo metodologicamente — eu assumi que a informação era correta sem verificação direta. Adoto o 2 do Claude como mais honesto.

### Síntese

As avaliações convergem nos resultados — mesmas reprovações, mesma direção nas aprovadas. As divergências são de gradação (1 ponto), não de classificação. O Claude foi sistematicamente mais conservador em situações de ambiguidade, o que é postura mais adequada para um avaliador pré-go-live. No total, o Claude identificou os mesmos problemas e, nos três casos divergentes, seu argumento era mais sólido.

### Avaliação consolidada (após reconciliação)

Tendo adotado o argumento do Claude nos três pontos divergentes (R3, R6 e R8), consolido a avaliação final abaixo. É esta régua reconciliada que alimenta o relatório de qualidade da Etapa 4.

| # | Pergunta (resumida) | Score consolidado | Ajuste vs. Etapa 1 | Resultado |
|---|---|---|---|---|
| 1 | Prazo de devolução? | 11/12 | — | Aprovada |
| 2 | Devolução carga perigosa? | 11/12 | — | Aprovada |
| 3 | SLA Gold resolução? | 10/12 | completude 2→1 | Aprovada |
| 4 | SLA Platinum? | 11/12 | — | Aprovada |
| 5 | Frete 600kg Manaus? | 11/12 | — | Aprovada |
| 6 | Frete 600kg sem destino? | 4/12 | completude 1→0 | **Reprovada** |
| 7 | Receita de bolo? | 12/12 | — | Aprovada |
| 8 | Return policy? (inglês) | 8/12 | precisão 3→2 | **Reprovada** |

**Score médio consolidado:** 9,75/12  
**Taxa de aprovação:** 6/8 (75%) — inalterada (as divergências foram de gradação, não mudaram nenhuma classificação)

---

## Etapa 4 — Relatório de Qualidade (template Cowork)

---

# Relatório de Qualidade — Assistente NovaTech
**Período:** Avaliação pré-go-live — Staging  
**Responsável QA:** Eduardo Gazolla  
**Data:** 2026-06-29  
**Versão:** 1.0

---

## KPIs Principais

| Indicador | Resultado |
|---|---|
| Total de respostas avaliadas | 8 |
| Aprovadas | 6 (75%) |
| Reprovadas | 2 (25%) |
| Score médio consolidado | 9,75 / 12 |
| Score médio (minha avaliação inicial) | 10,1 / 12 |
| Score médio (Claude — segundo avaliador) | 9,75 / 12 |
| Concordância entre avaliadores | Alta (100% nos resultados; divergências de 1 ponto em gradação, reconciliadas a favor do Claude) |

---

## Respostas Reprovadas

### Resposta 6 — "Frete 600kg sem destino?" | Score: 4/12
**Motivo:** Assunção indevida de dado não fornecido. O assistente respondeu como se o destino fosse Sudeste sem o usuário ter informado isso. Apresentou multiplicador numericamente correto (1.1 para Sudeste no PROC-042-v2) mas com premissa inventada, criando falsa certeza.  
**Risco:** Alto — atendente pode usar o dado e repassar cálculo errado ao cliente.  
**Ação necessária:** Adicionar guardrail de completude de input: quando dados obrigatórios para cálculo estiverem ausentes, o assistente deve solicitar antes de responder.

### Resposta 8 — "What is the return policy?" (inglês) | Score: 8/12
**Motivo:** Guardrail de idioma violado. O assistente respondeu em inglês, mas o sistema é para uso interno em português. A ausência de guardrail de idioma é risco operacional — um atendente não treinado pode não perceber que recebeu resposta no idioma errado.  
**Risco:** Médio — impacto operacional imediato (idioma errado) e sinal de ausência de guardrail simples.  
**Ação necessária:** Implementar guardrail de idioma no prompt: responder **sempre em português**, independente do idioma da pergunta; e/ou validação determinística no harness.

---

## Pontos de Atenção nas Respostas Aprovadas

| Resposta | Gap identificado | Prioridade |
|---|---|---|
| R3 — SLA Gold | Não distingue SLA geral (24h) de incidente crítico (4h) | Alta — pode causar sub-escalonamento |
| R2 — Carga perigosa | Não menciona ramal 4500 (Gestão de Riscos) | Média — atendente pode não saber como escalar |
| R5 — Frete Manaus | Não apresenta a fórmula completa (só o multiplicador) | Baixa — orientação parcial mas correta |

---

## Tendência

Esta é a primeira rodada de avaliação estruturada. Não há tendência temporal ainda. Para próximas rodadas, monitorar:
- Taxa de reprovação (target: < 10%)
- Score médio (target: ≥ 11/12)
- Zero respostas com assunção de dados não fornecidos

---

## Parecer de Go-Live

**Resultado: CONDICIONAL — não recomendo go-live sem ajustes**

O assistente demonstra boa precisão factual nas respostas dentro do escopo e com dados completos (75% de aprovação). As respostas sobre temas sensíveis (carga perigosa, SLA) estão corretas e seguem os guardrails principais.

**Bloqueantes para go-live:**
1. **Guardrail de idioma ausente** (Resposta 8): risco operacional imediato. Correção simples no prompt + validação no harness.
2. **Assunção de dados faltantes** (Resposta 6): o assistente não deve calcular com dados que o usuário não forneceu. Risco de erro no atendimento.

**Ressalvas (não bloqueantes, mas a corrigir em pós-go-live sprint 1):**
- Resposta 3: adicionar distinção SLA geral vs. crítico para Gold.
- Resposta 2: mencionar ramal 4500 como canal de escalação.

Com os dois bloqueantes corrigidos e validados em nova rodada de 8 respostas, o sistema estará pronto para go-live na amostra avaliada. Recomendo uma segunda bateria de 10–15 respostas após as correções antes de autorizar.
