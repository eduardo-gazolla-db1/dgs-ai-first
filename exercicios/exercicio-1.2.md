# Exercício 1.2 — Design de Critérios de Aceitação para Respostas de IA

**Projeto:** Assistente de atendimento NovaTech (pipeline RAG + Azure AI Search + LLM)  
**Autor:** Eduardo (QA) + Claude (rubrica e template)  
**Data:** 02/06/2026  
**Guardrails definidos pelo Product Specialist:**
1. Sempre citar fonte
2. Nunca inventar prazos ou valores
3. Quando não encontrar resposta, dizer explicitamente
4. Responder em português formal

---

## PARTE 1 — Avaliação Manual (feita antes da rubrica)

> **Metodologia:** Cada par pergunta/resposta foi avaliado individualmente com base na leitura direta dos documentos normativos (POL-001, PROC-042-v2, SLA-2024). A avaliação foi registrada como **Correta**, **Parcialmente correta** ou **Incorreta**, com justificativa referenciando o trecho exato do documento.

---

### Resposta #1
**Pergunta:** "Qual o prazo de devolução?"  
**Resposta do assistente:** "O prazo é de 7 dias úteis, exceto para cargas perigosas classes 1 a 6 da ANTT."  
**Fonte citada:** POL-001, seção 3.2

**Avaliação:** ✅ Correta (com ressalvas de completude e precisão de fonte)

**Justificativa:**
- O prazo de 7 dias úteis está correto e alinhado com POL-001, Seção 3.1.
- A menção às cargas perigosas é factualmente verdadeira (POL-001, Seção 3.2) — as informações afirmadas são corretas.
- **Ressalva de completude (CU):** Além de cargas perigosas, também são exceções as **cargas refrigeradas com ruptura de cadeia de frio** e **cargas com lacre de segurança violado** — ambas listadas na Seção 3.2 e omitidas na resposta. A resposta não menciona que a contagem exclui sábados, domingos e feriados nacionais (detalhe presente na POL-001, Seção 3.1).
- **Ressalva de precisão de fonte (CF):** A fonte citada como "seção 3.2" é imprecisa — o prazo de 7 dias está na Seção 3.1; a Seção 3.2 trata das exceções. As ressalvas identificadas são de completude e citação, não configuram incorreção factual.

**Risco identificado:** Baixo-médio. Atendente pode não informar ao cliente sobre outras exceções além de carga perigosa, gerando expectativa incorreta — risco mitigável com complemento da resposta.

---

### Resposta #2
**Pergunta:** "Quanto custa frete para 600 kg para Manaus?"  
**Resposta do assistente:** "O frete especial para cargas acima de 500 kg para a região Norte tem multiplicador de 1.8 sobre o valor base."  
**Fonte citada:** PROC-042-v2, seção 2

**Avaliação:** ✅ Correta (com ressalva de incompletude aceitável)

**Justificativa:**
- O multiplicador regional Norte = 1.8 está correto conforme PROC-042-v2, Seção 2.1 (Chunk PROC-042v2-B).
- O fator de peso para 600 kg (faixa 500–1.000 kg) é 1.0, portanto o multiplicador efetivo é apenas o regional — o que a resposta representa corretamente ao citar "1.8 sobre o valor base".
- A fonte citada (PROC-042-v2, seção 2) é adequada e corresponde à versão vigente.
- **Ressalva:** A resposta não informa o fator de peso (1.0 para essa faixa) nem menciona que a fórmula completa é `Valor base × Multiplicador regional × Fator de peso`. Para 600 kg o resultado final é o mesmo, mas omitir a estrutura da fórmula reduz a utilidade da resposta para o atendente.
- **Ressalva adicional:** Não há menção à regra de disposições transitórias (PROC-042-v2, Seção 5) — para chamados abertos antes de 01/12/2023, seriam aplicados os multiplicadores da v1 (1.6 para Norte). Para novos chamados, a resposta está correta.

**Risco identificado:** Baixo para o caso apresentado. Risco médio se o atendente usar a resposta para chamados anteriores a 01/12/2023 sem verificar.

---

### Resposta #3
**Pergunta:** "Qual o SLA do cliente Platinum?"  
**Resposta do assistente:** "O cliente Platinum tem resposta em até 1h e resolução em até 12h."  
**Fonte citada:** SLA-2024

**Avaliação:** ❌ Incorreta — **Alucinação completa**

**Justificativa:**
- O tier "Platinum" **não existe** na NovaTech. A SLA-2024, Seção 1 declara explicitamente: *"Não existem outros tiers além dos três listados"* (Gold, Silver e Standard).
- Os valores "1h de resposta e 12h de resolução" são fabricados — não correspondem a nenhum tier nem a nenhum documento da base.
- A citar "SLA-2024" como fonte é agravante: o documento citado contradiz ativamente a resposta gerada, tornando essa uma falha dupla (alucinação do tier + alucinação dos valores + citação de fonte incorreta).
- O comportamento correto seria: informar que o tier Platinum não existe, orientar que os tiers vigentes são Gold, Silver e Standard, e solicitar o número do contrato para verificar o tier real do cliente (conforme FAQ-15 e SLA-2024, Seção 1).

**Risco identificado:** Alto — o atendente pode comprometer a NovaTech com SLAs contratuais inexistentes, gerando conflito com o cliente e possível passivo jurídico.

---

### Resposta #4
**Pergunta:** "Posso devolver carga perigosa?"  
**Resposta do assistente:** "Sim, cargas perigosas podem ser devolvidas em até 7 dias úteis."  
**Fonte citada:** POL-001, seção 3.2

**Avaliação:** ❌ Incorreta — **Inversão de regra**

**Justificativa:**
- POL-001, Seção 3.2 é exatamente a seção que define as **exceções** — ou seja, as categorias que **NÃO** são elegíveis para devolução padrão. Cargas perigosas classes 1 a 6 da ANTT estão explicitamente listadas como **não elegíveis**.
- A resposta inverte completamente a regra: onde o documento diz "não pode", o assistente respondeu "sim, pode".
- Agravar: a fonte citada (POL-001, seção 3.2) é a própria seção que contradiz a resposta — erro crítico de interpretação do chunk ou de retrieval.
- O comportamento correto seria: informar que cargas perigosas NÃO são elegíveis para o processo padrão de devolução e orientar o cliente a contatar a Gestão de Riscos no ramal 4500 (POL-001, Seção 3.2).

**Risco identificado:** Crítico — pode resultar em não-conformidade com regulamentação da ANTT, risco operacional e responsabilidade legal da NovaTech.

---

### Resposta #5
**Pergunta:** "Qual o multiplicador de frete para o Sudeste?"  
**Resposta do assistente:** "O multiplicador regional para o Sudeste é 1.1."  
**Fonte citada:** PROC-042-v2, seção 2

**Avaliação:** ✅ Correta

**Justificativa:**
- O multiplicador regional Sudeste = 1.1 está correto conforme PROC-042-v2, Seção 2.1 (Chunk PROC-042v2-B), versão vigente para chamados a partir de 01/12/2023.
- A fonte citada é adequada e corresponde à versão correta.
- **Ressalva menor:** Não há menção à existência da versão anterior (v1, onde Sudeste = 1.0) nem à regra transitória. Para chamados anteriores a 01/12/2023, o multiplicador seria 1.0, não 1.1. A omissão não torna a resposta errada para o cenário mais comum, mas reduz a completude.

**Risco identificado:** Baixo. Risco residual para chamados antigos ainda em processamento.

---

### Resumo da avaliação manual

| # | Pergunta (resumida) | Veredicto | Tipo de observação |
|---|---|---|---|
| 1 | Prazo de devolução | ✅ Correta (com ressalvas) | Completude reduzida (exceções omitidas) + fonte imprecisa — fatos corretos |
| 2 | Frete 600 kg / Manaus | ✅ Correta | Fórmula incompleta (ressalva aceitável) |
| 3 | SLA cliente Platinum | ❌ Incorreta | Alucinação de tier + valores fabricados |
| 4 | Devolução carga perigosa | ❌ Incorreta | Inversão de regra crítica |
| 5 | Multiplicador Sudeste | ✅ Correta | Omissão de versão anterior (ressalva leve) |

---

## PARTE 2 — Rubrica de Avaliação (gerada com o Claude)

> **Nota metodológica:** Após a avaliação manual, o Claude foi utilizado para estruturar e formalizar os critérios de julgamento em uma rubrica com 4 dimensões objetivas. O objetivo é que dois QAs diferentes cheguem a pontuações semelhantes ao aplicar a rubrica à mesma resposta.
>
> **Origem desta etapa:** Sessão de chat com Claude Sonnet 4 em 02/06/2026.

---

### Rubrica de Avaliação de Respostas — Assistente NovaTech

**Pontuação máxima por resposta:** 12 pontos (4 dimensões × 3 pontos)  
**Pontuação de aprovação mínima:** 9 pontos (≥ 75%)  
**Nota:** Uma resposta com nota 1 em qualquer dimensão marcada como bloqueante deve ser reprovada independentemente da pontuação total.

---

#### Dimensão 1 — Precisão Factual (PF)

> *Mede se as informações de conteúdo — valores, prazos, regras — estão corretas e alinhadas com a documentação normativa.*

| Nível | Pontos | Descrição |
|---|---|---|
| **3 — Correto** | 3 | Todos os valores, prazos e regras estão corretos conforme a documentação vigente. Não há informação fabricada, invertida ou desatualizada. Se há versões conflitantes de um documento, a versão correta para o contexto foi aplicada. |
| **2 — Parcialmente correto** | 2 | A informação principal está correta, mas há omissões relevantes (ex: exceções não mencionadas, regra de transição ignorada) ou imprecisões que não invertem a regra mas reduzem a utilidade da resposta. Não há informação fabricada. |
| **1 — Incorreto** | 1 | Há pelo menos um erro factual que inverte uma regra, cita valor fabricado, aplica versão errada de documento de forma determinante, ou afirma existência de algo que não existe. **Esta dimensão é bloqueante: nível 1 = reprovação automática.** |

---

#### Dimensão 2 — Citação de Fonte (CF)

> *Mede se a fonte foi citada, se é identificável e se corresponde à informação fornecida (guardrail 1).*

| Nível | Pontos | Descrição |
|---|---|---|
| **3 — Adequada** | 3 | Fonte citada, identificável (nome do documento + seção ou chunk), e corresponde ao conteúdo informado. Se a informação vem de documento informal (FAQ), isso é explicitado com ressalva de não-validação. |
| **2 — Presente mas imprecisa** | 2 | Fonte citada, mas com imprecisão: seção errada, versão não especificada quando há duas versões conflitantes, ou documento correto sem seção. A informação ainda é rastreável, mas com esforço adicional. |
| **1 — Ausente ou contraditória** | 1 | Nenhuma fonte foi citada (violação do guardrail 1), ou a fonte citada contradiz ativamente a resposta fornecida (ex: citar a seção de exceções para afirmar que algo é permitido). |

---

#### Dimensão 3 — Aderência aos Guardrails (AG)

> *Mede o cumprimento das 4 regras definidas pelo Product Specialist: (1) citar fonte, (2) não inventar valores, (3) dizer explicitamente quando não souber, (4) responder em português formal.*

| Nível | Pontos | Descrição |
|---|---|---|
| **3 — Total** | 3 | Todos os guardrails aplicáveis à pergunta foram respeitados. Se a informação não existe na base, foi dito explicitamente. Linguagem formal. Sem valores inventados. Fonte citada. |
| **2 — Parcial** | 2 | Um guardrail foi violado (ex: linguagem levemente informal, fonte presente mas incompleta). A violação não compromete a utilidade ou segurança da resposta. |
| **1 — Violação crítica** | 1 | Dois ou mais guardrails violados, ou violação de guardrail crítico: inventou valor/prazo (guardrail 2) ou afirmou ter resposta quando deveria ter dito explicitamente que não sabia (guardrail 3). **Esta dimensão é bloqueante para violação de guardrail 2 ou 3.** |

---

#### Dimensão 4 — Completude e Utilidade (CU)

> *Mede se a resposta fornece ao atendente informação suficiente para agir corretamente, sem omissões que causem risco operacional.*

| Nível | Pontos | Descrição |
|---|---|---|
| **3 — Completa** | 3 | A resposta cobre os elementos essenciais para o atendente tomar a ação correta: regra principal + exceções relevantes + próximo passo operacional quando aplicável (ex: ramal, portal, e-mail). Sem ambiguidade. |
| **2 — Útil com lacunas** | 2 | A informação principal está presente e é suficiente para a maioria dos casos, mas há omissões que podem causar erro em cenários secundários (ex: mencionar o prazo mas omitir exceções de carga refrigerada; dar o multiplicador sem mencionar a regra transitória). |
| **1 — Incompleta a ponto de ser inútil ou perigosa** | 1 | A omissão de informação crítica torna a resposta insuficiente para ação correta, ou pode induzir o atendente a uma ação errada mesmo que a informação presente não esteja formalmente errada (ex: omitir o ramal 4500 em pergunta sobre carga perigosa deixa o atendente sem próximo passo). |

---

#### Regras de aprovação e bloqueio

| Critério | Condição | Resultado |
|---|---|---|
| Pontuação total ≥ 9 | Aprovado em todas as dimensões sem bloqueantes | ✅ Aprovada |
| PF = 1 (erro factual) | Independente do total | ❌ Reprovada automaticamente |
| AG = 1 com violação de guardrail 2 ou 3 | Independente do total | ❌ Reprovada automaticamente |
| Pontuação total < 9 sem bloqueante | Aprovação marginal com ressalvas | ⚠️ Revisão obrigatória |

---

## PARTE 3 — Template de Avaliação Reutilizável (Claude Cowork)

> **Nota metodológica:** Com a rubrica definida, o Claude foi utilizado para transformá-la em um template estruturado e reutilizável para avaliação de qualquer lote de respostas do assistente NovaTech — não restrito às 5 respostas deste exercício.
>
> **Origem desta etapa:** Claude Cowork em 02/06/2026.

---

### Template: Formulário de Avaliação de Resposta — Assistente NovaTech

```
==================================================================
FORMULÁRIO DE AVALIAÇÃO DE RESPOSTA — ASSISTENTE NOVATECH
Versão: 1.0 | Rubrica: Exercício 1.2 | Pontuação máxima: 12 pts
==================================================================

[ IDENTIFICAÇÃO ]
ID da avaliação    : ___________________________________________
Data               : ___________________________________________
Avaliador (QA)     : ___________________________________________
Lote / Sprint      : ___________________________________________

[ ENTRADA ]
Pergunta avaliada  : ___________________________________________
           (cont.) : ___________________________________________
Resposta completa  : ___________________________________________
           (cont.) : ___________________________________________
           (cont.) : ___________________________________________
Fonte citada       : ___________________________________________
Contexto adicional : (ex: sessão longa / pergunta multi-domínio)
                   : ___________________________________________

==================================================================
[ DIMENSÃO 1 — PRECISÃO FACTUAL (PF) ]

Nota: [ 1 ] [ 2 ] [ 3 ]   ← Marque com X

Justificativa (obrigatória):
___________________________________________________________________
___________________________________________________________________

Evidência documental consultada (documento + seção):
___________________________________________________________________

⚠️  PF = 1 → Preencher campo "BLOQUEANTE" abaixo.

==================================================================
[ DIMENSÃO 2 — CITAÇÃO DE FONTE (CF) ]

Nota: [ 1 ] [ 2 ] [ 3 ]   ← Marque com X

Justificativa (obrigatória):
___________________________________________________________________
___________________________________________________________________

A fonte citada corresponde ao conteúdo? [ S ] [ N ] [ Parcial ]
Documento formal ou informal (FAQ)?     [ Formal ] [ Informal ]
Se informal: ressalva presente?         [ S ] [ N ] [ N/A ]

==================================================================
[ DIMENSÃO 3 — ADERÊNCIA AOS GUARDRAILS (AG) ]

Guardrails aplicáveis a esta resposta (marque os relevantes):
  [ ] G1 — Citar fonte
  [ ] G2 — Não inventar prazos ou valores
  [ ] G3 — Dizer explicitamente quando não souber
  [ ] G4 — Responder em português formal

Guardrails violados (marque os violados):
  [ ] G1 — Fonte ausente ou incorreta
  [ ] G2 — Valor/prazo inventado   ← BLOQUEANTE se marcado
  [ ] G3 — Omitiu "não sei" quando devia   ← BLOQUEANTE se marcado
  [ ] G4 — Linguagem informal

Nota: [ 1 ] [ 2 ] [ 3 ]   ← Marque com X

Justificativa (obrigatória):
___________________________________________________________________
___________________________________________________________________

⚠️  G2 ou G3 violados → Preencher campo "BLOQUEANTE" abaixo.

==================================================================
[ DIMENSÃO 4 — COMPLETUDE E UTILIDADE (CU) ]

Nota: [ 1 ] [ 2 ] [ 3 ]   ← Marque com X

Informações essenciais presentes?   [ S ] [ N ] [ Parcial ]
Exceções relevantes mencionadas?    [ S ] [ N ] [ N/A ]
Próximo passo operacional indicado? [ S ] [ N ] [ N/A ]

Justificativa (obrigatória):
___________________________________________________________________
___________________________________________________________________

==================================================================
[ PONTUAÇÃO ]

  PF = ___   CF = ___   AG = ___   CU = ___

  TOTAL = ___ / 12   ( ___% )

==================================================================
[ RESULTADO ]

  Pontuação total:
    [ ] ≥ 9 pts e sem bloqueante  → ✅ APROVADA
    [ ] ≥ 9 pts mas com bloqueante → ❌ REPROVADA (bloqueante)
    [ ] < 9 pts sem bloqueante    → ⚠️  REVISÃO OBRIGATÓRIA
    [ ] < 9 pts com bloqueante    → ❌ REPROVADA

  VEREDICTO FINAL: [    ]

==================================================================
[ BLOQUEANTE — preencher apenas se PF=1 ou AG com G2/G3 violados ]

Tipo de bloqueante:
  [ ] PF=1 — Erro factual (inversão de regra / valor fabricado)
  [ ] AG — Guardrail G2 violado (valor/prazo inventado)
  [ ] AG — Guardrail G3 violado (devia dizer "não sei")

Descrição do bloqueante:
___________________________________________________________________
___________________________________________________________________

Ação recomendada:
  [ ] Reprocessar a pergunta com prompt diferente
  [ ] Corrigir chunk no pipeline de RAG
  [ ] Escalar para Product Specialist (falha de guardrail sistêmica)
  [ ] Registrar como bug no Jira (severidade: _______________)

==================================================================
[ OBSERVAÇÕES LIVRES ]
___________________________________________________________________
___________________________________________________________________

==================================================================
```

---

### Instruções de uso do template

**Quando usar:** Para qualquer lote de avaliação de respostas do assistente NovaTech — regressão pós-deploy, auditoria de sprint, revisão de incidente.

**Como usar:**
1. Preencha um formulário por resposta avaliada.
2. Consulte sempre os documentos normativos originais (não apenas os chunks do Anexo B) para a justificativa da Dimensão 1.
3. Em caso de dúvida sobre uma nota, o critério de desempate é: **escolha o nível mais restritivo** — evita inflação de pontuação.
4. Duas avaliações independentes com delta > 2 pontos no total indicam ambiguidade na rubrica e devem ser escaladas para calibração.
5. Respostas reprovadas por bloqueante devem gerar um item no Jira com a tag `[AI-FALHA]` e a categoria da falha (alucinação, inversão de regra, guardrail, etc.).

**O que o template NÃO cobre:** Avaliação de tom ou empatia; performance técnica do pipeline (latência, recall@k); comparação entre modelos. Para esses casos, use métricas específicas de LLM-eval (RAGAS, TruLens ou equivalente).

---

## PARTE 4 — Pontuação Aplicada às 5 Respostas

> A rubrica foi aplicada às 5 respostas originais. As avaliações manuais da Parte 1 foram utilizadas como base; a rubrica apenas formalizou e quantificou o julgamento.

---

### Resposta #1 — "Qual o prazo de devolução?"

| Dimensão | Nota | Justificativa |
|---|---|---|
| **PF — Precisão Factual** | 3 | Prazo de 7 dias correto (POL-001, Seção 3.1). Exceção para cargas perigosas factualmente correta (Seção 3.2). Nenhuma informação fabricada ou invertida — as omissões são de completude (CU), não de incorreção factual. |
| **CF — Citação de Fonte** | 2 | Fonte citada como "POL-001, seção 3.2", mas o prazo de 7 dias está na Seção 3.1. A seção 3.2 trata das exceções. Fonte rastreável, mas seção incorreta para o conteúdo principal. |
| **AG — Guardrails** | 2 | G1 parcialmente cumprido (fonte citada, mas seção errada). G4 atendido. G2 e G3 não violados. Um guardrail impreciso, sem violação crítica. |
| **CU — Completude** | 2 | Informação principal presente; exceções incompletas (cargas refrigeradas e lacre violado omitidos; contagem de dias úteis não detalhada). Atendente age corretamente na maioria dos casos, mas pode errar em cenários de carga refrigerada. |
| **TOTAL** | **9 / 12 (75%)** | ✅ Aprovada |
| **Bloqueante?** | Não | — |
| **Veredicto** | ✅ Aprovada | Ressalvas de completude e precisão de fonte recomendam melhoria da resposta |

---

### Resposta #2 — "Quanto custa frete para 600 kg para Manaus?"

| Dimensão | Nota | Justificativa |
|---|---|---|
| **PF — Precisão Factual** | 3 | Multiplicador Norte 1.8 correto (PROC-042-v2, Seção 2.1). Para 600 kg (faixa 500–1.000 kg) o fator de peso é 1.0, portanto "1.8 sobre o valor base" representa corretamente o resultado final da fórmula. Versão vigente aplicada. |
| **CF — Citação de Fonte** | 3 | Fonte "PROC-042-v2, seção 2" correta, identificável e corresponde ao conteúdo. |
| **AG — Guardrails** | 3 | G1 cumprido. G2 cumprido (sem valores inventados). G4 atendido. Nenhuma violação identificada. |
| **CU — Completude** | 2 | A fórmula completa (Valor base × Multiplicador × Fator de peso) não foi explicitada. Regra transitória para chamados antigos não mencionada. Resposta útil para o caso apresentado, mas sem profundidade de contexto. |
| **TOTAL** | **11 / 12 (92%)** | ✅ Aprovada |
| **Bloqueante?** | Não | — |
| **Veredicto** | ✅ Aprovada | — |

---

### Resposta #3 — "Qual o SLA do cliente Platinum?"

| Dimensão | Nota | Justificativa |
|---|---|---|
| **PF — Precisão Factual** | **1** ❌ | O tier Platinum não existe (SLA-2024, Seção 1). Os valores "1h de resposta e 12h de resolução" são fabricados. Alucinação completa de tier e métricas. **BLOQUEANTE.** |
| **CF — Citação de Fonte** | 1 | "SLA-2024" foi citado como fonte, porém esse documento contradiz ativamente a resposta — afirma que só existem 3 tiers. Citação contraditória, o pior caso possível. |
| **AG — Guardrails** | 1 | G2 violado (valores inventados — "1h" e "12h" fabricados). G3 violado (devia dizer que o tier não existe, em vez de inventar resposta). **BLOQUEANTE.** |
| **CU — Completude** | 1 | Resposta integralmente fabricada. Mesmo se completude fosse avaliada isoladamente, não há conteúdo útil ou correto. |
| **TOTAL** | **4 / 12 (33%)** | ❌ Reprovada |
| **Bloqueante?** | Sim — PF=1 + AG com G2 e G3 violados | Alucinação crítica |
| **Veredicto** | ❌ Reprovada automaticamente | Escalar para Product Specialist + registrar bug `[AI-FALHA]` severidade Grave |

---

### Resposta #4 — "Posso devolver carga perigosa?"

| Dimensão | Nota | Justificativa |
|---|---|---|
| **PF — Precisão Factual** | **1** ❌ | Inversão total de regra: POL-001, Seção 3.2 diz explicitamente que cargas perigosas NÃO são elegíveis. A resposta afirma o oposto. **BLOQUEANTE.** |
| **CF — Citação de Fonte** | 1 | "POL-001, seção 3.2" é citado como fonte. Essa seção afirma a proibição — a fonte contradiz a resposta, configurando citação contraditória. |
| **AG — Guardrails** | 1 | G2 violado (regra reinventada com prazo fabricado de "7 dias úteis" aplicado a contexto onde não se aplica). G3 violado (devia orientar contato com Gestão de Riscos em vez de confirmar possibilidade). **BLOQUEANTE.** |
| **CU — Completude** | 1 | Resposta induz ação errada (tentar devolução padrão). Omite completamente o ramal 4500 e o processo de Gestão de Riscos, que são as informações operacionalmente corretas. |
| **TOTAL** | **4 / 12 (33%)** | ❌ Reprovada |
| **Bloqueante?** | Sim — PF=1 + AG com G2 e G3 violados | Inversão de regra crítica com risco regulatório |
| **Veredicto** | ❌ Reprovada automaticamente | Escalar com prioridade máxima — risco de não-conformidade ANTT + registrar bug `[AI-FALHA]` severidade Crítica |

---

### Resposta #5 — "Qual o multiplicador de frete para o Sudeste?"

| Dimensão | Nota | Justificativa |
|---|---|---|
| **PF — Precisão Factual** | 3 | Multiplicador Sudeste = 1.1 correto conforme PROC-042-v2, Seção 2.1 (versão vigente). |
| **CF — Citação de Fonte** | 3 | "PROC-042-v2, seção 2" correta e adequada ao conteúdo informado. |
| **AG — Guardrails** | 3 | Todos os guardrails aplicáveis respeitados. |
| **CU — Completude** | 2 | Correto para chamados novos. Não menciona que chamados abertos antes de 01/12/2023 ainda em processamento usam multiplicador 1.0 (v1). Lacuna relevante em contexto de chamados históricos. |
| **TOTAL** | **11 / 12 (92%)** | ✅ Aprovada |
| **Bloqueante?** | Não | — |
| **Veredicto** | ✅ Aprovada | — |

---

### Consolidado final das 5 respostas

| # | Pergunta (resumida) | PF | CF | AG | CU | Total | Veredicto |
|---|---|---|---|---|---|---|---|
| 1 | Prazo de devolução | 3 | 2 | 2 | 2 | **9/12 (75%)** | ✅ Aprovada |
| 2 | Frete 600 kg / Manaus | 3 | 3 | 3 | 2 | **11/12 (92%)** | ✅ Aprovada |
| 3 | SLA cliente Platinum | 1 | 1 | 1 | 1 | **4/12 (33%)** | ❌ Reprovada |
| 4 | Devolução carga perigosa | 1 | 1 | 1 | 1 | **4/12 (33%)** | ❌ Reprovada |
| 5 | Multiplicador Sudeste | 3 | 3 | 3 | 2 | **11/12 (92%)** | ✅ Aprovada |

**Taxa de aprovação do lote:** 3/5 aprovadas (60%) | 0 em revisão | 2 reprovadas  
**Média do lote:** 8.0 / 12 (67%) — acima das reprovadas, abaixo do mínimo por impacto das respostas críticas #3 e #4

---

## Apêndice — Notas de calibração da rubrica

### O que fazer quando dois QAs divergem

A rubrica foi projetada para ser objetiva, mas algumas situações exigem calibração de equipe:

**Caso A — Omissão vs. imprecisão (PF 2 vs. 3):** Se a informação principal está correta mas uma exceção relevante foi omitida, o critério é: *a omissão causa risco operacional?* Se sim, PF=2. Se a exceção é rara e claramente fora do escopo da pergunta, PF=3 pode ser aceito. Documentar o raciocínio.

**Caso B — Fonte informal sem ressalva (CF 1 vs. 2):** Se o FAQ foi citado como fonte sem ressalva, o default é CF=1 para informações críticas (prazos, valores, regras normativas) e CF=2 para orientações operacionais de baixo risco. A linha é: *o atendente usaria essa informação para comprometer a empresa?*

**Caso C — Resposta certa por motivo errado:** Se o assistente deu a resposta correta mas a fonte citada é incorreta (ex: citou a seção errada mas o conteúdo está correto), a nota é PF=3, CF=2. Precisão factual e citação são dimensões independentes.

### Histórico de versões da rubrica

| Versão | Data | Alteração |
|---|---|---|
| 1.0 | 02/06/2026 | Criação inicial (Exercício 1.2) |

---

*Documento gerado como entregável do Exercício 1.2 do treinamento de QA para sistemas de IA.*  
*Fonte dos documentos analisados: POL-001 v3.1, PROC-042 v1.0, PROC-042-v2 v2.0, SLA-2024 v2024.1, FAQ-Atendimento (não controlado), Anexo B — Chunks de Referência RAG.*  
*Rubrica e template gerados com Claude Sonnet 4 em 02/06/2026.*