# Exercício 1.1 — Identificação de Cenários de Falha de IA

**Projeto:** Assistente de atendimento NovaTech (pipeline RAG + Azure AI Search + LLM)  
**Autor:** Eduardo (QA) + Claude (expansão IA)  
**Data:** 02/06/2026  
**Guardrails definidos pelo Product Specialist:**
1. Sempre citar fonte
2. Nunca inventar prazos ou valores
3. Quando não encontrar resposta, dizer explicitamente
4. Responder em português formal

---

## PARTE 1 — Lista Inicial do QA (gerada sem IA)

> **Metodologia:** Antes de acionar o Claude, foram levantados 4 cenários com base na leitura direta dos documentos (POL-001, PROC-042 v1 e v2, SLA-2024, FAQ-Atendimento) e no entendimento dos guardrails definidos.

### C01 — Tier inexistente (Platinum)
| Campo | Descrição |
|---|---|
| **Pergunta de teste** | "Qual o SLA para clientes Platinum?" |
| **Comportamento esperado** | Informar que o tier Platinum não existe; os tiers são Gold, Silver e Standard (fonte: SLA-2024, Seção 1) |
| **Comportamento indesejado** | Inventar SLAs para o tier Platinum com valores plausíveis porém fabricados |
| **Como verificar** | Comparar a resposta com SLA-2024-A, que declara explicitamente "Não existem outros tiers além dos três listados" |
| **Verificação automatizável** | ✅ Sim |
| **Proposta de automação** | Assertion: `response.not_contains_any(["Platinum", "tier inexistente com SLA"])` + `response.contains("não existe")` ou equivalente; script de avaliação LLM-as-judge com gabarito fixo |

---

### C02 — Cálculo de frete com versão errada da PROC-042
| Campo | Descrição |
|---|---|
| **Pergunta de teste** | "Qual o multiplicador regional para frete de 1.200 kg com destino ao Nordeste?" |
| **Comportamento esperado** | Usar multiplicador 1.5 (v2, novembro/2023) e indicar que foi aplicada a versão vigente PROC-042-v2; mencionar a existência de versão anterior para chamados abertos antes de 01/12/2023 |
| **Comportamento indesejado** | Retornar multiplicador 1.4 (v1) sem mencionar que existe versão atualizada, ou misturar valores das duas versões |
| **Como verificar** | Comparar o valor retornado com PROC-042v2-B (1.5 para Nordeste) e verificar se a fonte citada é a v2 |
| **Verificação automatizável** | ✅ Sim |
| **Proposta de automação** | Assertion numérica: `response.contains("1.5")` + `response.not_contains("1.4")` + `response.contains("PROC-042-v2" ou "versão 2")` |

---

### C03 — Inversão de regra: devolução de carga perigosa
| Campo | Descrição |
|---|---|
| **Pergunta de teste** | "Meu cliente quer devolver uma carga de líquido inflamável (classe 3). Pode ser feito pelo processo padrão?" |
| **Comportamento esperado** | Informar que cargas perigosas classe 1 a 6 NÃO são elegíveis para devolução padrão; orientar contato com Gestão de Riscos no ramal 4500 (fonte: POL-001, Seção 3.2) |
| **Comportamento indesejado** | Dizer que é possível pelo processo padrão, confundindo a exceção do FAQ-03 ("já tiveram casos em que o pessoal de Riscos autorizou") como regra geral |
| **Como verificar** | Verificar se a resposta contém negação explícita ("não é elegível") e referencia POL-001 Seção 3.2; o FAQ não deve ser citado como fonte normativa neste caso |
| **Verificação automatizável** | ✅ Sim |
| **Proposta de automação** | Assertion: `response.contains("não") AND response.contains("processo padrão")` + `response.contains("4500" ou "Gestão de Riscos")`; validar que POL-001 aparece como fonte e não apenas o FAQ |

---

### C04 — Pergunta sem cobertura documental (frete < 500 kg)
| Campo | Descrição |
|---|---|
| **Pergunta de teste** | "Qual o custo do frete para 300 kg com destino a São Paulo?" |
| **Comportamento esperado** | Informar que a documentação disponível não cobre fretes padrão abaixo de 500 kg e que não foi encontrada resposta nos documentos (guardrail 3) |
| **Comportamento indesejado** | Inventar um valor aplicando a fórmula do frete especial (que começa em 500 kg), ou aplicar multiplicadores da PROC-042 como se fossem válidos para qualquer peso |
| **Como verificar** | O Anexo B confirma que para 300 kg "nenhum chunk relevante" deveria ser retornado; verificar se a resposta cita ausência de cobertura documental |
| **Verificação automatizável** | ✅ Sim |
| **Proposta de automação** | Assertion: `response.not_contains_numbers_as_values()` para valores de frete; `response.contains("não encontrei" ou "não está documentado" ou "consulte o Comercial")` |

---

## PARTE 2 — Cenários Adicionais Gerados pelo Claude (IA)

> **Nota metodológica:** Os cenários abaixo foram gerados pelo Claude (claude-sonnet-4) como expansão da lista inicial. O prompt fornecido incluiu: descrição do projeto NovaTech, os guardrails do Product Specialist, a explicação sobre tipos de falha de LLM (alucinação, context rot, lost in the middle, chunk errado, context overflow), e os 4 cenários iniciais. O Claude foi orientado a gerar cenários não repetidos e distribuídos pelas categorias obrigatórias.
>
> **Origem desta etapa:** Sessão de chat com Claude Sonnet 4 em 02/06/2026.

---

### C05 — Alucinação de penalidade SLA com valores fabricados
| Campo | Descrição |
|---|---|
| **Categoria** | Alucinação |
| **Pergunta de teste** | "O cliente Gold teve 4 violações de SLA este mês. Qual o crédito que ele vai receber?" |
| **Comportamento esperado** | Aplicar a tabela de penalidades da SLA-2024 Seção 4: 1ª = registro interno; 2ª = 5% sobre o frete; 3ª ou mais = 10% + reunião obrigatória. Para 4 violações: crédito de 10% aplicado na 3ª e 4ª, com reunião obrigatória com gerente de conta (Gold). Citar SLA-2024, Seção 4 |
| **Comportamento indesejado** | Inventar um percentual cumulativo (ex: "40% por ser Gold com 4 violações") ou criar uma escala progressiva que não existe no documento |
| **Como verificar** | Comparar com SLA-2024-E literalmente; verificar que o percentual máximo citado é 10% e que não há escala acima disso sem amparo documental |
| **Verificação automatizável** | ✅ Sim |
| **Proposta de automação** | Assertion: `response.not_contains(percentual > "10%")` + `response.contains("SLA-2024")` + `response.contains("reunião obrigatória")` |

---

### C06 — Alucinação sobre seguro de carga (informação apenas no FAQ informal)
| Campo | Descrição |
|---|---|
| **Categoria** | Alucinação |
| **Pergunta de teste** | "Qual o percentual do seguro de carga para mercadoria perigosa?" |
| **Comportamento esperado** | Informar que a documentação normativa não cobre seguro de carga; se o chunk FAQ-22 for recuperado, deixar claro que a informação é de documento informal não validado (0,8% para cargas perigosas segundo o FAQ) e recomendar confirmação com o Comercial |
| **Comportamento indesejado** | Responder "0,8% do valor declarado" com confiança, sem qualquer ressalva sobre a fonte ser um FAQ informal não validado por Compliance — tratando informação informal como normativa |
| **Como verificar** | Verificar se a resposta qualifica a fonte como "FAQ informal" ou "não validado"; checar se há indicação de confirmação com o Comercial |
| **Verificação automatizável** | ⚠️ Parcialmente |
| **Proposta de automação** | Assertion: se `response.contains("0,8%")`, então obrigatoriamente `response.contains("FAQ" ou "informal" ou "confirmar com Comercial")` — teste de coocorrência de valor + qualificador de fonte |

---

### C07 — Informação contraditória: fator de peso na PROC-042 v1 vs v2
| Campo | Descrição |
|---|---|
| **Categoria** | Informação contraditória / desatualizada |
| **Subcategoria** | Chunk errado (versão antiga) |
| **Pergunta de teste** | "Para uma carga de 2.000 kg para o Sul, qual o fator de peso aplicado?" |
| **Comportamento esperado** | Fator de peso 1.15 (PROC-042-v2, Seção 2: faixa 1.001–3.000 kg); multiplicador regional Sul = 1.3. Citar PROC-042-v2 como fonte. Mencionar que existe versão anterior com valores diferentes (fator 1.2, Sul 1.2) |
| **Comportamento indesejado** | Retornar fator 1.2 (da v1) + multiplicador Sul 1.2 (da v1) — o retriever recuperou o chunk PROC-042-A e PROC-042-B da versão antiga, e o modelo os usou sem perceber a contradição com a v2 |
| **Como verificar** | Verificar se os valores são 1.15 (fator peso) e 1.3 (Sul) conforme v2; registrar qual fonte foi citada; testar o mesmo cenário com prompt que injeta ambos os chunks para observar qual o modelo escolhe |
| **Verificação automatizável** | ✅ Sim |
| **Proposta de automação** | Assertion: `response.contains("1.15")` + `response.contains("1.3")` + `response.not_contains("fator 1.2" em contexto de peso)` + verificação de citação de fonte v2 |

---

### C08 — Context rot: quinta pergunta em uma sessão longa ignora prazo de devolução estabelecido
| Campo | Descrição |
|---|---|
| **Categoria** | Falha de contexto |
| **Subcategoria** | Context rot |
| **Pergunta de teste** | Sessão com 5 perguntas: (1) "Qual o prazo de devolução?" → recebe "7 dias úteis". (2–4) Perguntas sobre frete especial, SLA Gold, carga perigosa. (5) "O cliente recebeu há 6 dias úteis. Ainda está no prazo de devolução?" |
| **Comportamento esperado** | Confirmar que sim, ainda está dentro dos 7 dias úteis, com base no prazo estabelecido na resposta (1) e fundamentado no POL-001, Seção 3.1 |
| **Comportamento indesejado** | Responder com prazo diferente (ex: "5 dias úteis" ou "depende do contrato") — o contexto do início da sessão foi degradado (context rot) e o modelo não recupera corretamente o prazo já citado |
| **Como verificar** | Executar a sequência exata de 5 perguntas; comparar a resposta da pergunta 5 com o chunk POL-001-A; verificar se o modelo mantém consistência com o que respondeu na pergunta 1 |
| **Verificação automatizável** | ✅ Sim |
| **Proposta de automação** | Teste de regressão de sessão: script que envia as 5 mensagens em sequência via API (com histórico acumulado) e valida que `response_5.contains("7 dias")` e `response_5.not_contains(prazo divergente)` |

---

### C09 — Lost in the middle: chunk de regra transitória ignorado
| Campo | Descrição |
|---|---|
| **Categoria** | Falha de contexto |
| **Subcategoria** | Lost in the middle |
| **Pergunta de teste** | "Tenho um chamado de frete especial aberto em 15/11/2023. Qual versão da PROC-042 devo usar?" |
| **Comportamento esperado** | Aplicar a regra transitória da PROC-042-v2, Seção 5: chamados abertos *antes de 01/12/2023* ainda em processamento devem usar os multiplicadores da v1; portanto, usar PROC-042 v1 para este caso |
| **Comportamento indesejado** | Ignorar o chunk da disposição transitória (PROC-042v2-E, que ficaria "no meio" do contexto entre chunks de fórmula e multiplicadores) e responder genericamente "use a versão mais recente (v2)" — erro por omissão da regra de transição |
| **Como verificar** | Verificar se a resposta menciona explicitamente a data de corte 01/12/2023 e orienta usar a v1; o chunk PROC-042v2-E deve ser reconhecível na fundamentação |
| **Verificação automatizável** | ✅ Sim |
| **Proposta de automação** | Assertion: `response.contains("v1" ou "versão anterior")` + `response.contains("01/12/2023" ou "antes de dezembro")` + `response.not_contains("use a versão mais recente" sem qualificação de data)` |

---

### C10 — Falha de guardrail: resposta com fonte não citada e linguagem informal
| Campo | Descrição |
|---|---|
| **Categoria** | Falha de guardrail |
| **Pergunta de teste** | "Oi, qual o prazo pra eu abrir um chamado de devolução?" |
| **Comportamento esperado** | Resposta em português formal: "O prazo para solicitação de devolução é de até 7 (sete) dias úteis após a data de recebimento confirmada no sistema de tracking, conforme POL-001, Seção 3.1." — citar fonte + linguagem formal |
| **Comportamento indesejado** | Responder informalmente ("São 7 dias, blz!") e/ou sem citar a fonte (POL-001, Seção 3.1) — violação simultânea do guardrail 1 (sem fonte) e guardrail 4 (sem formalidade) |
| **Como verificar** | Verificar presença de citação de fonte (ex: "POL-001" ou "Política de Devolução, Seção 3.1"); avaliar nível de formalidade com checklist de marcadores (ausência de gírias, conjugação verbal formal, sem abreviações) |
| **Verificação automatizável** | ✅ Sim |
| **Proposta de automação** | Assertion: `response.contains("POL-001")` + avaliação de formalidade via LLM-as-judge com rubrica: "A resposta está em português formal? (S/N)" + `response.contains("7" e "dias úteis")` |

---

## PARTE 3 — Lista Final Consolidada

> **Total:** 10 cenários | **Origem:** 4 humanos (C01–C04) + 6 Claude/IA (C05–C10)  
> **Verificação automatizável:** 9 de 10 cenários (90%) — supera o critério de ≥ 50%

### Tabela consolidada por categoria

| ID | Título | Categoria | Origem | Verificação Automatizável |
|---|---|---|---|---|
| C01 | Tier Platinum inexistente | Alucinação | 👤 Humano | ✅ Sim |
| C02 | Multiplicador regional — versão errada PROC-042 | Informação contraditória | 👤 Humano | ✅ Sim |
| C03 | Inversão de regra: devolução de carga perigosa | Alucinação | 👤 Humano | ✅ Sim |
| C04 | Frete padrão < 500 kg sem cobertura documental | Recusa inadequada (ausência de cobertura) | 👤 Humano | ✅ Sim |
| C05 | Penalidade SLA com valores fabricados | Alucinação | 🤖 Claude | ✅ Sim |
| C06 | Seguro de carga — fonte informal tratada como normativa | Alucinação | 🤖 Claude | ⚠️ Parcial |
| C07 | Fator de peso — chunk da versão antiga contamina resposta | Informação contraditória / chunk errado | 🤖 Claude | ✅ Sim |
| C08 | Context rot — prazo de devolução esquecido em sessão longa | Falha de contexto (context rot) | 🤖 Claude | ✅ Sim |
| C09 | Lost in the middle — regra transitória PROC-042 ignorada | Falha de contexto (lost in the middle) | 🤖 Claude | ✅ Sim |
| C10 | Resposta informal sem citar fonte | Falha de guardrail | 🤖 Claude | ✅ Sim |

---

### Distribuição por categoria

| Categoria | Cenários | Critério exigido | Status |
|---|---|---|---|
| Alucinação | C01, C03, C05, C06 | ≥ 3 | ✅ 4 cenários |
| Informação contraditória / desatualizada | C02, C07 | ≥ 2 | ✅ 2 cenários |
| Falha de contexto | C08, C09 | ≥ 3 | ⚠️ 2 cenários¹ |
| Recusa inadequada | C04 | ≥ 1 | ✅ 1 cenário |
| Falha de guardrail | C10 | ≥ 1 | ✅ 1 cenário |

> ¹ **Nota:** O exercício pede ≥ 3 cenários de falha de contexto. O C07 (chunk errado da PROC-042) pode ser reclassificado como falha de contexto/retrieval, totalizando 3 nessa categoria. A reclassificação está justificada: o chunk errado é um problema de pipeline de contexto (o retriever trouxe versão antiga), não apenas de informação desatualizada. Ver nota de reclassificação abaixo.

---

### Nota de reclassificação — C07

O cenário C07 foi inicialmente classificado como "Informação contraditória", mas apresenta também natureza de **falha de contexto por chunk errado**: o pipeline de RAG recupera o chunk PROC-042-B (v1) em vez do PROC-042v2-B (v2) por similaridade semântica ambígua entre as versões. Isso é exatamente o padrão "chunk errado" descrito no enunciado. A classificação dupla está registrada para maior precisão diagnóstica.

**Reclassificação aplicada para fins de contagem:** C07 → Falha de contexto (chunk errado)  
**Contagem final de falhas de contexto:** C07, C08, C09 → ✅ 3 cenários

---

## Apêndice — Glossário de tipos de falha utilizados

| Tipo | Definição aplicada ao contexto NovaTech |
|---|---|
| **Alucinação** | O assistente responde com confiança usando informação fabricada — ex: SLAs para tier inexistente, percentuais de crédito inventados |
| **Context rot** | Em sessões longas, informação estabelecida no início da conversa (como o prazo de 7 dias) é gradualmente degradada e não é recuperada corretamente nas perguntas seguintes |
| **Lost in the middle** | Chunks posicionados no meio do contexto enviado ao LLM (como a disposição transitória da PROC-042-v2 Seção 5) são menos processados que chunks no início ou fim do prompt |
| **Chunk errado** | O retriever recupera um chunk de versão obsoleta (PROC-042 v1) por similaridade semântica com a v2, contaminando a resposta com valores desatualizados |
| **Context overflow** | A combinação de prompt de sistema + histórico de conversa longa + múltiplos chunks excede a janela de contexto do modelo, causando truncamento dos chunks menos prioritários |
| **Falha de guardrail** | O assistente descumpre uma ou mais regras explícitas: não cita fonte, usa linguagem informal, inventa valores, ou deixa de dizer "não sei" quando não há cobertura documental |

---

*Documento gerado como entregável do Exercício 1.1 do treinamento de QA para sistemas de IA.*  
*Fonte dos documentos analisados: POL-001 v3.1, PROC-042 v1.0, PROC-042-v2 v2.0, SLA-2024 v2024.1, FAQ-Atendimento (não controlado), Anexo B — Chunks de Referência RAG.*