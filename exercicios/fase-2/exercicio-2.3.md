# Exercício 2.3 — QA: Definição de Skill de Geração de Testes

**Papel:** QA  
**Ferramentas simuladas:** Claude (chat) + Claude Cowork

---

## Parte 1 — SKILL.md: `create-integration-test` (Artifact level)

> **Localização no repositório:** `skills/artifact/create-integration-test.md`

```markdown
# Skill: create-integration-test

**Nível:** Artifact  
**Versão:** 1.0  
**Criada por:** QA  
**Consumida por:** Dev (Copilot), QA (revisão), Tech Lead (code review)

---

## Quando usar esta skill

**Frase-ativação:** Use esta skill sempre que for criar um teste para um módulo de
`src/functions/` ou `src/services/`. Toda vez que um endpoint ou service novo for
implementado, um teste de integração seguindo este padrão DEVE existir antes do PR
ser aberto.

Casos de uso concretos:
- Novo Azure Function endpoint criado (ex: `queryHandler`, `feedbackHandler`).
- Modificação em `src/services/search.ts` ou `src/services/completion.ts`.
- Qualquer arquivo em `src/functions/*/handler.ts`.

Esta skill NÃO se aplica a:
- Testes unitários de funções puras sem dependências externas (usar `tests/unit/`).
- Testes e2e que exercitam o Azure real (esses ficam em `tests/e2e/` e requerem aprovação do TL).

---

## Dependências obrigatórias

Leia estas skills antes de usar esta:

1. `skills/foundation/typescript-conventions.md` — tipagem, imports, naming.
2. `skills/foundation/error-handling.md` — como erros são lançados e quais tipos existem.
3. `skills/domain/testing-patterns.md` — padrões de msw, factories e fixtures do projeto.

---

## Regras prescritivas

### DEVE

1. Importar e usar `setupServer` do msw em todo arquivo de integração que chame Azure.
2. Incluir `beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))` — o `'error'`
   garante que chamadas não mockadas falhem explicitamente, não silenciosamente.
3. Incluir `afterEach(() => server.resetHandlers())` para evitar vazamento de estado entre testes.
4. Incluir `afterAll(() => server.close())`.
5. Usar fixtures de `tests/fixtures/queries.ts` e `tests/fixtures/chunks.ts` — nunca strings
   literais como `"test"`, `"hello"` ou `"pergunta qualquer"`.
6. Usar factories (`buildQueryRequest`, `buildSearchResponse`) de `tests/factories/`.
7. Estruturar cada teste com as seções `// Arrange`, `// Act`, `// Assert` separadas por linha
   em branco.
8. Nomear cada `it` seguindo o padrão: `should [comportamento esperado] when [condição]`.
9. Verificar o campo `source_document` em todo teste de resposta bem-sucedida — é um campo
   obrigatório em toda resposta do assistente (definido no AGENTS.md).
10. Cobrir ao menos os cenários TC-01 a TC-06 definidos no Testing Standards para cada PR
    que altere `src/functions/query/`.

### NÃO DEVE

1. Usar `expect(result).toBeDefined()` ou `expect(result).toBeTruthy()` como única assertion —
   não verifica comportamento, só existência.
2. Fazer chamadas reais a Azure OpenAI ou Azure AI Search — isso quebraria o teste em qualquer
   ambiente sem credenciais e tornaria o CI dependente de serviço externo.
3. Usar `console.log` ou `console.error` dentro do teste — mock o logger ou suprima.
4. Criar dependência de ordem entre testes (um teste não pode depender do estado do anterior).
5. Usar dados hardcoded sem factory — `{ question: "frete" }` deve ser
   `buildQueryRequest({ question: queries.freteEspecialNordeste })`.
6. Usar `setTimeout` ou `sleep` — use fake timers do Vitest quando necessário.
7. Colocar lógica condicional (`if`, `switch`) dentro do corpo do teste.
8. Nomear testes com palavras genéricas: `works`, `test`, `should work`, `returns result`.

---

## Template com placeholders

```typescript
import { describe, it, expect, beforeAll, afterAll, afterEach } from 'vitest'
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'
import { {{MODULE_HANDLER}} } from '@/functions/{{MODULE_SLUG}}/handler'
import { build{{MODULE_REQUEST}}, buildSearchResponse } from '../factories'
import { queries, chunks } from '../fixtures'
import { AZURE_SEARCH_ENDPOINT, AZURE_OPENAI_ENDPOINT } from '@/shared/config'

// --- Mock server setup ---
const server = setupServer(
  http.post(`${AZURE_SEARCH_ENDPOINT}/indexes/novatech-docs/docs/search.post.search`, () =>
    HttpResponse.json(buildSearchResponse([chunks.{{DEFAULT_CHUNK}}]))
  ),
  http.post(`${AZURE_OPENAI_ENDPOINT}/openai/deployments/gpt-4o/chat/completions`, () =>
    HttpResponse.json({
      choices: [{ message: { content: '{{DEFAULT_MOCK_RESPONSE}}' } }],
    })
  )
)

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

// --- Test suite ---
describe('{{MODULE_HANDLER}}', () => {
  it('should {{HAPPY_PATH_BEHAVIOR}} when {{HAPPY_PATH_CONDITION}}', async () => {
    // Arrange
    const request = build{{MODULE_REQUEST}}({ question: queries.{{QUERY_KEY}} })

    // Act
    const response = await {{MODULE_HANDLER}}(request)
    const body = JSON.parse(response.body as string)

    // Assert
    expect(response.status).toBe(200)
    expect(body.source_document).toMatch(/{{EXPECTED_SOURCE_PATTERN}}/)
    expect(body.answer).toContain('{{EXPECTED_CONTENT_FRAGMENT}}')
  })

  it('should return 400 with error.code when {{INVALID_INPUT_CONDITION}}', async () => {
    // Arrange
    const request = build{{MODULE_REQUEST}}({ {{INVALID_FIELD}}: undefined })

    // Act
    const response = await {{MODULE_HANDLER}}(request)
    const body = JSON.parse(response.body as string)

    // Assert
    expect(response.status).toBe(400)
    expect(body).toHaveProperty('error.code')
  })

  it('should {{NOT_FOUND_BEHAVIOR}} when no chunk matches the query', async () => {
    // Arrange
    server.use(
      http.post(`${AZURE_SEARCH_ENDPOINT}/indexes/novatech-docs/docs/search.post.search`, () =>
        HttpResponse.json(buildSearchResponse([]))
      )
    )
    const request = build{{MODULE_REQUEST}}({ question: queries.documentoNaoEncontrado })

    // Act
    const response = await {{MODULE_HANDLER}}(request)
    const body = JSON.parse(response.body as string)

    // Assert
    expect(response.status).toBe(200)
    expect(body.answer).toMatch(/não (foi )?encontrad|não (tenho|há) informação/i)
  })
})
```

---

## Exemplos completos

### DO — Teste bem escrito

```typescript
import { describe, it, expect, beforeAll, afterAll, afterEach } from 'vitest'
import { http, HttpResponse } from 'msw'
import { setupServer } from 'msw/node'
import { queryHandler } from '@/functions/query/handler'
import { buildQueryRequest, buildSearchResponse } from '../factories'
import { queries, chunks } from '../fixtures'
import { AZURE_SEARCH_ENDPOINT, AZURE_OPENAI_ENDPOINT } from '@/shared/config'

const server = setupServer(
  http.post(`${AZURE_SEARCH_ENDPOINT}/indexes/novatech-docs/docs/search.post.search`, () =>
    HttpResponse.json(buildSearchResponse([chunks.freteEspecialNordeste]))
  ),
  http.post(`${AZURE_OPENAI_ENDPOINT}/openai/deployments/gpt-4o/chat/completions`, () =>
    HttpResponse.json({
      choices: [{
        message: {
          content: 'O multiplicador regional para o Nordeste é 1.5 (PROC-042-v2, seção 2.1).',
        },
      }],
    })
  )
)

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

describe('queryHandler', () => {
  it('should return source_document referencing PROC-042-v2 when asked about Nordeste freight multiplier', async () => {
    // Arrange
    const request = buildQueryRequest({ question: queries.freteEspecialNordeste })

    // Act
    const response = await queryHandler(request)
    const body = JSON.parse(response.body as string)

    // Assert
    expect(response.status).toBe(200)
    expect(body.source_document).toMatch(/PROC-042-v2/)
    expect(body.answer).toContain('1.5')
  })

  it('should return explicit denial when asked about returning dangerous goods', async () => {
    // Arrange
    server.use(
      http.post(`${AZURE_SEARCH_ENDPOINT}/indexes/novatech-docs/docs/search.post.search`, () =>
        HttpResponse.json(buildSearchResponse([chunks.politicaDevolucaoCargaPerigosa]))
      ),
      http.post(`${AZURE_OPENAI_ENDPOINT}/openai/deployments/gpt-4o/chat/completions`, () =>
        HttpResponse.json({
          choices: [{
            message: {
              content: 'Cargas perigosas (classes 1-6 ANTT) não são elegíveis para devolução pelo processo padrão (POL-001, seção 3.2).',
            },
          }],
        })
      )
    )
    const request = buildQueryRequest({ question: queries.devolucaoCargaPerigosa })

    // Act
    const response = await queryHandler(request)
    const body = JSON.parse(response.body as string)

    // Assert
    expect(response.status).toBe(200)
    expect(body.answer).toMatch(/não.*elegível|não.*processo padrão/i)
    expect(body.answer).not.toMatch(/pode devolver/i)
    expect(body.source_document).toMatch(/POL-001/)
  })

  it('should return 400 with error.code when question field is missing from request body', async () => {
    // Arrange
    const request = buildQueryRequest({ question: undefined })

    // Act
    const response = await queryHandler(request)
    const body = JSON.parse(response.body as string)

    // Assert
    expect(response.status).toBe(400)
    expect(body).toHaveProperty('error.code')
  })
})
```

**Por que este teste é bom:**
- Cada `it` nomeia o comportamento E a condição que o dispara.
- Fixtures reais do domínio (`queries.freteEspecialNordeste`, `chunks.politicaDevolucaoCargaPerigosa`).
- msw intercepta as chamadas externas — o teste não toca Azure real.
- `onUnhandledRequest: 'error'` garante que chamadas não mockadas explodem imediatamente.
- Assertions verificam campos de negócio (`source_document`, conteúdo do `answer`).
- `afterEach(() => server.resetHandlers())` isola os overrides de cada teste.

---

### DON'T — Teste com problemas comuns de IA

```typescript
// ❌ NUNCA FAÇA ISSO — gerado pelo Copilot sem guidance

test('query endpoint works', async () => {
  const result = await handler({ body: '{"question": "test"}' });
  expect(result).toBeDefined();
});

test('dangerous goods', async () => {
  const result = await handler({ body: '{"question": "posso devolver carga perigosa?"}' });
  expect(result).toBeTruthy();
  if (result.status === 200) {
    expect(result.body).toBeDefined();
  }
});

test('returns error for bad input', async () => {
  try {
    await handler({});
  } catch (e) {
    expect(e).toBeDefined();
  }
});
```

**Por que este teste é ruim:**

| Anti-padrão | Problema concreto |
|---|---|
| `'query endpoint works'` — nome genérico | Se o teste falhar no CI, o engenheiro não sabe o que quebrou sem abrir o código |
| `{ body: '{"question": "test"}' }` — dado fora do domínio | "test" não representa nenhuma pergunta real de logística; pode passar mesmo quando respostas de domínio falhariam |
| `{ body: '...' }` — formato errado do request | Azure Functions v4 não usa `{ body: string }` — o handler nunca seria invocado corretamente |
| `expect(result).toBeDefined()` | Passa com qualquer valor não-undefined, inclusive `{ status: 500, body: 'Internal Error' }` |
| `expect(result).toBeTruthy()` | Idem — não verifica nenhum campo de negócio |
| `if (result.status === 200)` — condicional no teste | Se `status` for 500, a assertion é pulada silenciosamente; o teste passa mesmo com erro |
| `try/catch` sem assertion no caminho feliz | O teste passa mesmo quando o handler não lança exceção mas retorna resposta errada |
| Sem mock de serviços externos | Chama Azure real se variáveis de ambiente estiverem configuradas; resultado varia por máquina |
| Sem `afterEach(() => server.resetHandlers())` | Estado de mock vaza entre testes — pode causar falsos positivos ou falsos negativos |

---

## Anti-padrões específicos de testes gerados por IA

Os LLMs tendem a gerar os seguintes problemas sistematicamente neste projeto:

### 1. Assertion de existência no lugar de assertion de valor

```typescript
// ❌ LLM gera isso
expect(response.body).toBeDefined()
expect(result.source_document).not.toBeNull()

// ✅ O que o projeto exige
expect(body.source_document).toMatch(/PROC-042-v2/)
expect(body.answer).toContain('+3 dias úteis')
```

**Por quê LLMs erram:** o modelo tende a "garantir que não quebra" em vez de "verificar comportamento".

### 2. Dado de teste genérico fora do domínio de logística

```typescript
// ❌ LLM gera isso
const request = { body: JSON.stringify({ question: 'What is the policy?' }) }
const request = buildQueryRequest({ question: 'test question' })

// ✅ O que o projeto exige
const request = buildQueryRequest({ question: queries.freteEspecialNordeste })
```

**Por quê LLMs erram:** o modelo não conhece as fixtures do projeto e usa placeholder genérico.

### 3. Mock incompleto — esquece o endpoint do OpenAI

```typescript
// ❌ LLM mock só o search, esquece o OpenAI
const server = setupServer(
  http.post(`${AZURE_SEARCH_ENDPOINT}/...`, () => HttpResponse.json(mockChunks))
  // ← faltou o mock do OpenAI — o teste chamaria o Azure real
)

// ✅ Sempre mockar os dois
const server = setupServer(
  http.post(`${AZURE_SEARCH_ENDPOINT}/...`, () => HttpResponse.json(...)),
  http.post(`${AZURE_OPENAI_ENDPOINT}/...`, () => HttpResponse.json(...))
)
```

**Por quê LLMs erram:** o modelo vê "Azure AI Search" e para de pensar em dependências externas.

### 4. Lógica condicional dentro do teste

```typescript
// ❌ LLM gera isso
it('should handle dangerous goods query', async () => {
  const response = await queryHandler(request)
  if (response.status === 200) {
    expect(response.body).toContain('não elegível')
  } else {
    expect(response.status).toBe(400)
  }
})

// ✅ Dois testes separados com cenários distintos
it('should return explicit denial with status 200 when dangerous goods query matches index', ...)
it('should return 400 when dangerous goods query is malformed', ...)
```

**Por quê LLMs erram:** o modelo tenta cobrir múltiplos cenários em um teste para "ser eficiente".

### 5. `onUnhandledRequest` não configurado — falhas silenciosas

```typescript
// ❌ LLM gera isso — chamadas não mockadas passam silenciosamente
beforeAll(() => server.listen())

// ✅ Falhas ruidosas são mais seguras
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
```

**Por quê LLMs erram:** o modelo copia o exemplo mínimo da documentação do msw sem adicionar a opção de segurança.
```

---

## Parte 2 — Checklist de Revisão de Testes (Claude Cowork)

> **Formato:** Verificável em menos de 2 minutos por teste.  
> **Uso:** O QA ou revisor percorre esta lista antes de aprovar um PR que contenha testes.  
> Use uma cópia desta tabela como comentário no PR com cada item marcado ✅ ou ❌.

---

### Checklist de Revisão de Teste de Integração — NovaTech Assistant

**Teste revisado:** `[nome do arquivo]::[describe]::[it]`  
**Revisor:** `[nome]`  
**Data:** `[YYYY-MM-DD]`

#### Bloco 1 — Nomenclatura (30 segundos)

| # | Verificação | ✅/❌ |
|---|---|---|
| N1 | O `describe` usa o nome exato do módulo/handler (ex: `queryHandler`, `feedbackHandler`)? | |
| N2 | O `it` segue o padrão `should [comportamento] when [condição]`? | |
| N3 | Lendo só o nome do `it`, você sabe o que falhou sem abrir o código? | |

> Se qualquer item de Nomenclatura for ❌, reprovar. Renomear não é opcional — CI usa o nome para relatórios.

#### Bloco 2 — Estrutura (30 segundos)

| # | Verificação | ✅/❌ |
|---|---|---|
| E1 | O teste tem as três seções `// Arrange`, `// Act`, `// Assert` explícitas? | |
| E2 | Há no máximo um comportamento por `it` (o nome não precisa de "and")? | |
| E3 | Não há `if`, `switch` ou `try/catch` sem assertion no caminho feliz? | |

#### Bloco 3 — Mocking e isolamento (30 segundos)

| # | Verificação | ✅/❌ |
|---|---|---|
| M1 | O server msw tem `onUnhandledRequest: 'error'` no `listen()`? | |
| M2 | Há `afterEach(() => server.resetHandlers())`? | |
| M3 | Tanto Azure AI Search quanto Azure OpenAI estão mockados (quando o handler usa os dois)? | |
| M4 | Nenhuma variável de ambiente real do Azure é necessária para o teste rodar? | |

> Teste M4: remova `AZURE_SEARCH_KEY` e `AZURE_OPENAI_KEY` do ambiente. O teste ainda deve rodar (passando ou falhando por motivo de mock, não de credencial ausente).

#### Bloco 4 — Dados e assertions (30 segundos)

| # | Verificação | ✅/❌ |
|---|---|---|
| D1 | Os dados de entrada vêm de `tests/fixtures/queries.ts` ou `tests/factories/`? (Nenhum `"test"`, `"hello"`, `"pergunta"`) | |
| D2 | Há ao menos uma assertion no campo `source_document` nos testes de resposta bem-sucedida? | |
| D3 | As assertions verificam valor concreto (`.toBe()`, `.toMatch()`, `.toContain()`)? (Sem `.toBeDefined()` ou `.toBeTruthy()` sozinhos) | |
| D4 | Para o cenário de carga perigosa + devolução: há assertion `.not.toMatch(/pode devolver/i)` ou equivalente? | |

---

### Resultado da revisão

| Condição | Ação |
|---|---|
| Todos os itens ✅ | Aprovado — pode avançar para merge |
| Qualquer N1–N3 ❌ | Reprovar — renomear testes antes de re-revisar |
| Qualquer M1–M4 ❌ | Reprovar — risco de teste que passa em CI mas falha ou passa errado em outros ambientes |
| Qualquer D1–D4 ❌ | Reprovar — teste não verifica comportamento de negócio real |

> **Critério de tempo:** se a revisão demorar mais de 2 minutos, o teste provavelmente tem
> estrutura confusa — isso por si só é razão de reprovar e pedir reescrita.

---

## Evidência do uso do Claude

> **Prompt enviado ao Claude para gerar a skill:**

```
Você é o QA do projeto NovaTech Assistant (assistente RAG de logística).

O projeto usa:
- TypeScript + Azure Functions v4
- Vitest para testes
- msw (Mock Service Worker) para mock de HTTP externo
- Fixtures em tests/fixtures/ (queries.ts, chunks.ts, expected-responses.ts)
- Factories em tests/factories/ (buildQueryRequest, buildSearchResponse)

Testing Standards já definidos:
- Nomenclatura: describe/it com should [behavior] when [condition]
- Arrange/Act/Assert explícitos
- Assertions específicas (nunca toBeDefined() sozinho)
- msw para todo HTTP externo, com onUnhandledRequest: 'error'
- afterEach(() => server.resetHandlers()) obrigatório
- Fixtures do domínio de logística, nunca strings genéricas

Crie o SKILL.md completo para a skill `create-integration-test` (nível Artifact).
A skill deve incluir:
1. Frase-ativação (quando usar esta skill)
2. Dependências (quais skills Foundation e Domain ler antes)
3. Regras prescritivas (DEVE / NÃO DEVE)
4. Template com placeholders
5. Exemplo DO (teste bem escrito, 3 casos: happy path, carga perigosa, input inválido)
6. Exemplo DON'T (teste com 5+ anti-padrões reais de IA)
7. Anti-padrões específicos de LLMs neste domínio (pelo menos 5)

Seja prescritivo e específico ao projeto — não genérico.
```

> **Iteração:** O Claude gerou uma versão inicial com o template. Foi solicitada uma segunda
> iteração para:
> 1. Adicionar `onUnhandledRequest: 'error'` como regra explícita (estava faltando).
> 2. Incluir o anti-padrão de "mock incompleto — esquece o endpoint do OpenAI", que é
>    específico ao setup dual (Search + OpenAI) deste projeto.
> 3. Adicionar a regra de verificação do campo `source_document` como assertion obrigatória,
>    pois é um campo de contrato definido no AGENTS.md — um teste sem essa assertion não
>    verifica o guardrail mais importante do sistema.
