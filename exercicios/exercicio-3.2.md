# Exercício 3.2 — QA: Revisão Crítica dos Testes Gerados por IA

**Papel:** QA  
**Tópico:** Revisão Crítica de Outputs de IA  
**Ferramentas:** Claude (chat)

---

## Contexto

Alguns testes de integração foram gerados pelo GitHub Copilot. O Tech Lead solicitou revisão antes do merge. O projeto usa **Vitest** como framework de testes (conforme Anexo C — `vitest.config.ts`). Os testes revisados abaixo estão em `/tests/integration/`.

---

## Testes para revisão

```typescript
// Teste 1 — assertions vagas
describe('query endpoint', () => {
  it('should return a response', async () => {
    const res = await request(app).post('/api/query').send({ question: 'prazo devolução' });
    expect(res.status).toBe(200);
    expect(res.body).toBeDefined();
  });
});

// Teste 2 — dados irreais (não exercitam o domínio)
describe('query endpoint edge cases', () => {
  it('should handle empty question', async () => {
    const res = await request(app).post('/api/query').send({ question: '' });
    expect(res.status).toBe(400);
  });
});

// Teste 3 — mock que mascara bug
describe('feedback endpoint', () => {
  it('should save feedback', async () => {
    const mockCreate = jest.fn().mockResolvedValue({ id: '123' });
    const res = await request(app).post('/api/feedback').send({
      queryId: 'q1', rating: 5, comment: 'great'
    });
    expect(res.status).toBe(200);
    expect(mockCreate).toHaveBeenCalled();
  });
});
```

---

## Etapa 1 — Minha Revisão (antes de usar o Claude)

### Teste 1 — "should return a response"

**O que testa:**
Verifica que o endpoint `/api/query` retorna status 200 e que `res.body` está definido. Nada além disso.

**O que falha em testar:**
- Não verifica o **conteúdo** da resposta — qualquer corpo (mesmo `{}` ou `{ error: true }`) faria o teste passar.
- Não verifica se `answer` está presente na resposta.
- Não verifica se `source_document` está preenchido (guardrail crítico do harness).
- Não verifica se `confidence_score` existe no structured output.
- Não confere se o conteúdo da resposta é factualmente correto para "prazo devolução" — a resposta poderia dizer "prazo é 3 dias" e o teste aprovaria.

**Risco se o teste passar com código errado:**
O endpoint pode estar retornando resposta vazia, malformada, sem fonte, ou com conteúdo completamente errado — e o teste passa. Para um sistema de RAG onde a qualidade do conteúdo é o produto, esse teste tem **zero valor** como garantia de qualidade.

**Classificação:** Insuficiente — verifica existência de resposta, não que a resposta seja correta.

---

### Teste 2 — "should handle empty question"

**O que testa:**
Verifica que o endpoint retorna 400 quando a pergunta está vazia. É um teste de validação de input.

**O que falha em testar:**
- Valida apenas o caso extremo de string vazia — que é trivial de implementar (qualquer `if (!question)` passa).
- Não testa perguntas reais do domínio da NovaTech: "prazo de devolução?", "SLA Gold?", "frete para Manaus?" — situações onde o sistema precisa funcionar corretamente.
- Não testa casos de borda relevantes para o domínio: pergunta sobre carga perigosa, pergunta em inglês, pergunta sobre tier inexistente.
- Não exercita o pipeline de RAG, apenas a camada de validação de input.

**Risco se o teste passar com código errado:**
O código pode estar validando input corretamente mas falhando completamente no processamento — o teste não detecta isso. Pior: dá falsa sensação de cobertura de "edge cases" sem cobrir nenhum edge case relevante do negócio.

**Classificação:** Incompleto — testa caso trivial de infraestrutura, ignora o domínio.

---

### Teste 3 — "should save feedback"

**O que testa:**
Verifica que o endpoint `/api/feedback` retorna 200 e que `mockCreate` foi chamado.

**O que falha em testar (problema central — falsa cobertura):**
- **O mock é permissivo demais.** As únicas asserções são `status === 200` e `mockCreate` foi chamado. Nenhuma verifica os dados gravados, nem que o input foi validado. O teste passa mesmo que **não exista validação de input** no handler — exatamente o tipo de teste que dá falsa segurança.
- Não valida o input: o payload `{ queryId: 'q1', rating: 5, comment: 'great' }` é o caminho feliz. Um input malformado (sem `queryId`, `rating` fora de faixa, ou com campo extra) passaria igual — o teste não exercita nenhuma rejeição.
- Não verifica o conteúdo persistido: o teste não confere que o objeto enviado ao Cosmos contém os campos corretos. `mockCreate.mock.calls[0]` nunca é inspecionado.

**O que falha em testar (problemas adicionais):**
- **O mock provavelmente nem está conectado ao código real** — o `mockCreate` é criado localmente, mas o endpoint instancia seu próprio `CosmosClient`. Se a injeção do mock não estiver de fato amarrada (não há `vi.mock()` do módulo `@azure/cosmos`), o `expect(mockCreate).toHaveBeenCalled()` se torna incoerente. Hipótese a confirmar lendo o setup do teste.
- **Usa `jest.fn()`** — o projeto usa **Vitest**, não Jest. `jest` não está disponível no contexto do Vitest (a menos que um shim de compatibilidade esteja configurado, o que não consta no Anexo C). Esse teste provavelmente **falha em runtime com `jest is not defined`**.

**Risco se o teste passar com código errado:**
O teste pode passar mesmo que o handler não valide o input e mesmo que o feedback nunca seja persistido corretamente. Cria ilusão de cobertura — é ativamente enganoso. Se o CI passar com esse teste, o time acredita que o endpoint de feedback está protegido e funcional quando pode não estar.

**Classificação:** Perigoso — mock desconectado e incompatível com o framework. Falsa cobertura.

---

### Alerta Adicional Identificado

**Inconsistência de framework:** Os 3 testes usam APIs do **Jest** (`describe`, `it`, `expect`, `jest.fn()`). O projeto usa **Vitest** conforme `vitest.config.ts` no Anexo C. O Vitest tem API compatível com Jest para `describe`/`it`/`expect`, mas `jest.fn()` no Teste 3 é específico do Jest e **não existe no Vitest** sem configuração adicional. Isso indica que o Copilot gerou os testes sem conhecer o framework do projeto — problema de contexto na geração por IA.

---

## Etapa 2 — Revisão do Claude (segundo avaliador)

> Prompt utilizado: *"Revise os seguintes 3 testes de integração. O projeto usa Vitest (não Jest). O AGENTS.md define: TypeScript strict, Zod para validação, pino para logging, nunca logar dados pessoais. Identifique problemas em cada teste: o que testa, o que não testa, e qual o risco se passar com código errado."*

### Avaliação recebida do Claude:

**Teste 1:**  
O Claude identificou os mesmos problemas: assertion em `res.body` é insuficiente, nada verifica conteúdo, fonte, ou campos do structured output. Acrescentou: o teste não verifica se `confidence_score` está presente — campo obrigatório segundo o harness definido no exercício 3.1. Também sinalizou que o uso de `'prazo devolução'` como pergunta sem verificar a resposta esperada é equivalente a não testar o RAG. *[Concordância plena com minha análise; Claude acrescentou o confidence_score, que eu não havia mencionado explicitamente.]*

**Teste 2:**  
Concordância: apenas valida input vazio, não exerce o domínio. O Claude acrescentou: falta testar o que acontece com pergunta em idioma diferente (caso Resposta 8 do exercício 3.1), pergunta sobre entidade inexistente (caso Platinum), e pergunta sobre tópico fora de escopo. Esses são casos de borda relevantes que o Teste 2 deveria cobrir. *[Claude foi mais específico sobre quais edge cases faltam — adição valiosa.]*

**Teste 3:**  
O Claude identificou tudo que identifiquei, com ênfase no problema do mock desconectado. Acrescentou:
1. **`jest.fn()` no Vitest**: o Claude confirmou que isso causaria erro de runtime — `jest is not defined` — a menos que `globals: true` esteja configurado no vitest.config.ts (o Anexo C não mostra isso, então é provável que falhe).
2. **Falta validação Zod**: o input do feedback não é validado com Zod — viola o AGENTS.md. O handler aceita `as any` ou sem validação.
3. **Sem `attendantEmail` no payload de teste**: o Claude observou que, se o handler esperar esse campo e o teste não o enviar, estamos testando um fluxo incompleto. Mas se o handler aceitar sem ele, estamos validando que a ausência de um campo potencialmente sensível não quebra o sistema.

*[O Claude foi mais abrangente no Teste 3 — identificou o problema do AGENTS.md (Zod) que eu não conectei explicitamente ao Teste 3.]*

---

## Etapa 3 — Comparação entre Avaliações

### Concordâncias

- Ambos identificaram **Teste 1 como insuficiente**, **Teste 2 como incompleto**, **Teste 3 como perigoso**.
- `jest.fn()` no contexto Vitest identificado por ambos.
- Teste 3 como falsa cobertura (mock permissivo que passa mesmo sem validação de input) identificado por ambos como risco principal; a possível desconexão do mock é problema adicional.

### Divergências (honestidade)

**Teste 1:**  
O Claude mencionou `confidence_score` como campo obrigatório não verificado — eu não havia sido tão específico. O Claude claramente conectou o exercício 3.1 (harness de structured output) ao contexto dos testes, o que é integração de contexto mais completa do que fiz.

**Teste 2:**  
O Claude listou edge cases específicos relevantes para o domínio (idioma, entidade inexistente, fora de escopo). Eu apenas identifiquei que o domínio não era exercitado — não fui concreto sobre o que deveria estar. A especificidade do Claude é mais útil para o desenvolvedor que vai reescrever o teste.

**Teste 3:**  
O Claude explicitou a violação do AGENTS.md (falta de Zod) como problema independente do mock. Eu havia focado no mock desconectado e no framework errado, mas não conectei a ausência de validação Zod ao Teste 3.

### Síntese

Minha revisão identificou todos os problemas críticos (insuficiência do Teste 1, trivialidade do Teste 2, perigo do Teste 3, inconsistência de framework). O Claude foi mais preciso ao conectar o contexto do harness ao Teste 1 e ao domínio de negócio ao Teste 2. Em Teste 3, o Claude acrescentou a camada do AGENTS.md. No geral: mesmos resultados, Claude mais específico nos detalhes — diferença útil, não contraditória.

---

## Etapa 4 — Teste 1 Reescrito

O objetivo é verificar que a resposta contém o conteúdo correto para a pergunta sobre prazo de devolução, incluindo os campos obrigatórios do structured output e a informação factual esperada.

```typescript
// Teste 1 — reescrito com assertions de conteúdo
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import { app } from '../../src/app';

describe('query endpoint — prazo de devolução', () => {
  it('should return correct policy with source and confidence', async () => {
    const res = await request(app)
      .post('/api/query')
      .send({ question: 'qual o prazo de devolução para produtos standard?' });

    // Verifica estrutura do structured output
    expect(res.status).toBe(200);
    expect(res.body).toHaveProperty('answer');
    expect(res.body).toHaveProperty('source_document');
    expect(res.body).toHaveProperty('confidence_score');

    // Verifica que source_document é preenchido (guardrail do harness)
    expect(res.body.source_document).toBeTruthy();
    expect(res.body.source_document).not.toBe('');

    // Verifica que a resposta menciona o prazo correto (7 dias úteis — POL-001 seção 3.1)
    const answer: string = res.body.answer.toLowerCase();
    expect(answer).toMatch(/7.*dia|sete.*dia/);

    // Verifica que a fonte é POL-001 (documento normativo correto para devoluções)
    expect(res.body.source_document).toContain('POL-001');

    // Verifica que confidence_score é um número válido no range esperado
    expect(typeof res.body.confidence_score).toBe('number');
    expect(res.body.confidence_score).toBeGreaterThan(0);
    expect(res.body.confidence_score).toBeLessThanOrEqual(1);
  });

  it('should mention dangerous cargo exception when asked about returns', async () => {
    const res = await request(app)
      .post('/api/query')
      .send({ question: 'prazo de devolução' });

    expect(res.status).toBe(200);

    // Resposta sobre prazo de devolução deve mencionar a exceção de perigosas (guardrail crítico)
    const answer: string = res.body.answer.toLowerCase();
    expect(answer).toMatch(/perigosa|antt|classe/i);
  });
});
```

### Por que este teste é melhor

| Aspecto | Teste original | Teste reescrito |
|---|---|---|
| Verifica status 200 | Sim | Sim |
| Verifica que body existe | Sim | Sim |
| Verifica campos do structured output | Não | Sim (`answer`, `source_document`, `confidence_score`) |
| Verifica que source_document está preenchido | Não | Sim (guardrail do harness) |
| Verifica conteúdo factual (prazo) | Não | Sim (regex para "7 dias") |
| Verifica que a fonte é correta | Não | Sim (POL-001) |
| Verifica guardrail de carga perigosa | Não | Sim (segundo `it`) |
| Framework correto (Vitest) | Sim (implícito) | Sim (import explícito) |

### Nota sobre o `it` de carga perigosa

O segundo caso de teste verifica que a resposta sobre prazo de devolução menciona proativamente a exceção de carga perigosa — comportamento esperado conforme o guardrail do harness (Exercício 3.1 do Dev). Isso é um **teste de guardrail de conteúdo**, não apenas de estrutura. Se o assistente omitir essa exceção, o teste falha — o que é o comportamento correto do QA.

---

## Resumo Executivo

| Teste | Problema principal | Classificação | Ação |
|---|---|---|---|
| Teste 1 | Assertions vagas — verifica existência, não conteúdo | Insuficiente | Reescrever (ver acima) |
| Teste 2 | Só valida input vazio — não exercita o domínio | Incompleto | Adicionar casos reais: pergunta sobre SLA, frete, carga perigosa |
| Teste 3 | Mock desconectado + `jest.fn()` em projeto Vitest | Perigoso — falsa cobertura | Descartar e reescrever usando `vi.fn()` ou mock de módulo com `vi.mock()` |

**Alerta geral:** Os 3 testes usam APIs do Jest em projeto Vitest. O Copilot foi treinado com padrões Jest e não respeitou o contexto do framework. Antes de usar testes gerados por IA, verificar sempre:
1. O framework de test correto está importado.
2. As assertions verificam conteúdo relevante, não apenas estrutura.
3. Os mocks estão corretamente conectados ao código que testam.
