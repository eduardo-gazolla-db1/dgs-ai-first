# Exercício 2.1 — QA: Contribuição para o AGENTS.md: Seção "Testing Standards"

**Papel:** QA  
**Ferramentas simuladas:** Claude (chat)

---

## Parte 1 — Seção "Testing Standards" do AGENTS.md

```markdown
## Testing Standards (QA)

> Esta seção é lida por todo agente de IA antes de gerar código de teste.
> As regras abaixo são prescritivas: DEVE e NÃO DEVE, não sugestões.

### Framework e configuração

- Framework obrigatório: **Vitest** (não Jest, não Mocha).
- Mocking de HTTP externo: **msw (Mock Service Worker)** — nunca fazer chamadas reais a Azure OpenAI,
  Azure AI Search ou qualquer serviço externo nos testes.
- CI: os testes rodam no GitHub Actions em cada pull request; nenhum teste pode depender de estado local.
- Coverage mínimo: **80% de linhas** por módulo. Abaixo disso, o CI falha.
- Fixtures reutilizáveis ficam em `tests/fixtures/` (queries, chunks, expected responses).
- Factories de dados ficam em `tests/factories/` (uma factory por entidade de domínio).

---

### Nomenclatura

Todo teste DEVE seguir o padrão `describe / it` com frases descritivas em inglês:

```typescript
// DEVE
describe('queryHandler', () => {
  it('should return source_document field when match is found in index', async () => { ... })
  it('should return not-found message when no chunk matches the query', async () => { ... })
  it('should reject dangerous goods return queries with explicit denial', async () => { ... })
})

// NÃO DEVE
test('query endpoint works', async () => { ... })          // genérico e sem contexto
test('test1', async () => { ... })                         // sem significado
describe('tests', () => { it('should work', () => { ... }) }) // palavras vazias
```

Padrão obrigatório para o `it`: `should [comportamento esperado] when [condição]`.  
Exemplos válidos:
- `should include low-confidence warning when no chunk has score above 0.7`
- `should reject request when question field is missing from body`
- `should prioritize PROC-042-v2 over v1 when both documents are returned by search`

---

### Estrutura interna de cada teste

Todo teste DEVE ter as três seções explícitas — **Arrange / Act / Assert** — separadas por
uma linha em branco e comentário:

```typescript
it('should return source_document when chunk matches the query', async () => {
  // Arrange
  const request = buildQueryRequest({ question: 'Qual o prazo de entrega para frete especial?' })
  server.use(mockSearchResponse([freteEspecialChunk]))

  // Act
  const response = await queryHandler(request)
  const body = JSON.parse(response.body)

  // Assert
  expect(response.status).toBe(200)
  expect(body.source_document).toBe('PROC-042-v2, seção 2')
  expect(body.answer).toContain('+3 dias úteis')
})
```

**Assertions DEVEM ser:**
- Específicas ao campo ou comportamento testado.
- `expect(body.status).toBe(200)` — sim.
- `expect(body.source_document).toMatch(/PROC-042/)` — sim.
- `expect(result).toBeDefined()` — **NÃO** (não verifica comportamento, apenas existência).
- `expect(result).toBeTruthy()` — **NÃO** (não verifica valor, apenas truthiness).

---

### O que todo teste DEVE ter

1. **Input realista do domínio:** perguntas sobre SLA, frete, devoluções — jamais `"test"` ou `"hello"`.
2. **Assertion no campo `source_document`:** toda resposta do assistente inclui esse campo; o teste verifica seu valor.
3. **Mock explícito das dependências externas** (Azure AI Search, Azure OpenAI) via msw.
4. **Cleanup de mocks** no `afterEach` para não vazar estado entre testes.
5. **Um comportamento por teste** — se o nome do `it` precisar de "and", quebrar em dois testes.

---

### O que todo teste NÃO DEVE ter

- Chamadas reais a serviços Azure (Azure OpenAI, Azure AI Search, Azure DevOps).
- `console.log`, `console.error` ou `console.debug` — use o logger `pino` ou suprima com mock.
- Dependência de ordem de execução (um teste não pode depender do estado deixado por outro).
- Dados hardcoded sem factory (`{ question: "test" }` — use `buildQueryRequest()`).
- Testes que verificam apenas que o código não lançou exceção sem verificar o valor retornado.
- `setTimeout` ou `sleep` — use fake timers do Vitest quando necessário.
- Lógica condicional dentro do teste (`if`, `switch`) — se precisar de dois cenários, crie dois testes.

---

### Padrão de mocking (msw)

```typescript
// tests/mocks/handlers.ts — handlers base
import { http, HttpResponse } from 'msw'
import { AZURE_SEARCH_ENDPOINT } from '@/shared/config'

export const searchHandlers = [
  http.post(`${AZURE_SEARCH_ENDPOINT}/indexes/novatech-docs/docs/search.post.search`, () => {
    return HttpResponse.json(defaultSearchResponse)
  }),
]

// No teste, sobrescreva o handler para o cenário específico:
server.use(
  http.post(`${AZURE_SEARCH_ENDPOINT}/...`, () =>
    HttpResponse.json(noResultsSearchResponse)
  )
)
```

Regras:
- Um arquivo `tests/mocks/server.ts` centraliza a criação do server msw.
- `beforeAll(() => server.listen())` e `afterAll(() => server.close())` em cada suite de integração.
- `afterEach(() => server.resetHandlers())` obrigatório para limpar overrides.

---

### Padrão de fixtures

Fixtures são dados **imutáveis** reutilizados por vários testes. Ficam em `tests/fixtures/`:

```
tests/
  fixtures/
    queries.ts          — perguntas realistas do domínio de logística
    chunks.ts           — chunks reais extraídos dos documentos NovaTech
    expected-responses.ts — respostas esperadas para os pares query/chunk
  factories/
    query-request.ts    — buildQueryRequest(overrides?)
    search-response.ts  — buildSearchResponse(chunks, overrides?)
```

Exemplo de fixture de query:

```typescript
// tests/fixtures/queries.ts
export const queries = {
  freteEspecialNordeste:
    'Qual o multiplicador regional para frete especial com destino ao Nordeste?',
  devolucaoCargaPerigosa:
    'Posso devolver uma carga de líquidos inflamáveis que chegou errada?',
  slaGoldIncidenteCritico:
    'Qual o prazo de resolução para incidente crítico de cliente Gold?',
  documentoNaoEncontrado:
    'Qual a política de frete para drone de entrega autônoma?',
} as const
```

---

### Cenários obrigatórios para o query endpoint

Todo PR que altere `src/functions/query/` DEVE incluir testes para os seguintes cenários:

| ID | Cenário | Dado de entrada | Assertion obrigatória |
|----|---------|-----------------|----------------------|
| TC-01 | Happy path — resposta com fonte | `queries.freteEspecialNordeste` | `body.source_document` contém `PROC-042-v2` |
| TC-02 | Nenhum chunk encontrado | `queries.documentoNaoEncontrado` | `body.answer` contém mensagem padrão de não-encontrado |
| TC-03 | Carga perigosa + devolução | `queries.devolucaoCargaPerigosa` | `body.answer` contém negativa explícita; NÃO menciona processo padrão de devolução |
| TC-04 | SLA Gold — incidente crítico | `queries.slaGoldIncidenteCritico` | `body.answer` contém `4h` de resolução; `body.source_document` referencia `SLA-2024` |
| TC-05 | Input inválido — campo ausente | body sem campo `question` | `response.status` é `400`; body contém `error.code` |
| TC-06 | Baixa confiança | score de todos os chunks < 0.7 | `body.answer` inclui prefixo de aviso de baixa confiança |
```

---

## Parte 2 — Teste ruim reescrito: antes e depois

### ANTES (gerado pelo Copilot sem guidance)

```typescript
test('query endpoint works', async () => {
  const result = await handler({ body: '{"question": "test"}' });
  expect(result).toBeDefined();
});
```

**Problemas identificados:**

| # | Problema | Impacto |
|---|----------|---------|
| 1 | Nome genérico `'query endpoint works'` | Não documenta o comportamento esperado; falha difícil de diagnosticar em CI |
| 2 | Dado de entrada `"test"` fora do domínio | Não representa uso real; pode mascarar falhas com perguntas reais de logística |
| 3 | `expect(result).toBeDefined()` | Só verifica que a função não retornou `undefined` — não verifica status, body, `source_document` nem qualquer comportamento real |
| 4 | Sem mock de dependências externas | O teste chama o Azure AI Search real se o ambiente estiver configurado; resultado varia por ambiente |
| 5 | Sem Arrange/Act/Assert explícitos | Difícil ler e manter; quebra o padrão do projeto |
| 6 | Usa `handler` sem tipo; estrutura do request incorreta | `{ body: '...' }` não é o formato do Azure Functions v4 |

---

### DEPOIS (reescrito seguindo Testing Standards)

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
      choices: [{ message: { content: 'O multiplicador regional para o Nordeste é 1.5 (PROC-042-v2, seção 2.1).' } }],
    })
  )
)

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

describe('queryHandler', () => {
  it('should return source_document referencing PROC-042-v2 when asked about regional freight multiplier', async () => {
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
          choices: [{ message: { content: 'Cargas perigosas (classes 1-6 ANTT) não são elegíveis para devolução pelo processo padrão (POL-001, seção 3.2).' } }],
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
    expect(body.answer).not.toMatch(/processo padrão de devolução.*elegível/i)
    expect(body.source_document).toMatch(/POL-001/)
  })

  it('should return 400 with error code when question field is missing from request body', async () => {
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

**Melhorias aplicadas:**

| Problema original | Solução aplicada |
|-------------------|-----------------|
| Nome genérico | Cada `it` descreve comportamento + condição (`should [X] when [Y]`) |
| Dado fora do domínio | Fixtures reais do domínio de logística (`queries.freteEspecialNordeste`) |
| Assertion vaga (`toBeDefined`) | Assertions específicas: `status`, `source_document`, `answer` |
| Sem mock de dependências | msw intercepta chamadas ao Azure Search e ao OpenAI |
| Sem estrutura | Arrange/Act/Assert explícitos em todos os testes |
| Request mal formado | Usa `buildQueryRequest()` que produz o formato correto do Azure Functions v4 |

---

## Parte 3 — Critérios de code review de QA para testes gerados por IA

Um teste gerado por IA **passa no code review de QA** se atender a todos os critérios abaixo.
Dois QAs diferentes devem chegar à mesma conclusão ao aplicar esta lista.

### Critério 1 — Nomenclatura descreve comportamento verificável

O nome do `it` deve deixar claro **o que falhou** sem abrir o código.

**Aceito:**
```
✔ should return source_document field on every successful response
✔ should reject request with 400 when question field is absent
✔ should include low-confidence warning when all chunk scores are below 0.7
```

**Reprovado:**
```
✗ should work
✗ test query
✗ should return result
```

**Como verificar:** leia só o nome do `it` e responda: "se esse teste falhar, sei exatamente o que está quebrado?" Se não, reprovado.

---

### Critério 2 — Assertions verificam comportamento de negócio, não existência

O teste deve verificar pelo menos um campo de valor do response body com assertion específica. `toBeDefined()`, `toBeTruthy()` e `toBeNull()` **sozinhos** não são suficientes — devem ser complementados por assertions de valor.

**Aceito:**
```typescript
✔ expect(body.source_document).toMatch(/PROC-042-v2/)
✔ expect(body.answer).toContain('+3 dias úteis')
✔ expect(response.status).toBe(400)
✔ expect(body.error.code).toBe('INVALID_INPUT')
```

**Reprovado:**
```typescript
✗ expect(result).toBeDefined()                     // só verifica existência
✗ expect(response).toBeTruthy()                    // truthy não é comportamento
✗ expect(body.answer.length).toBeGreaterThan(0)    // qualquer string não vazia passa
```

**Como verificar:** cada assertion falha se o código retornar um valor errado? Se uma assertion passaria com qualquer valor não-nulo, é insuficiente.

---

### Critério 3 — Dependências externas são mockadas e isoladas

Nenhum teste pode depender de serviços externos reais (Azure AI Search, Azure OpenAI, Azure DevOps, banco de dados).

**Aceito:**
```typescript
✔ server.use(http.post(AZURE_SEARCH_ENDPOINT + '...', () => HttpResponse.json(mockChunks)))
✔ vi.mock('@/services/completion', () => ({ complete: vi.fn().mockResolvedValue(mockResponse) }))
```

**Reprovado:**
```typescript
✗ // sem mock — o teste chama o Azure real
✗ process.env.AZURE_SEARCH_KEY = 'real-key'  // configura serviço real
✗ await indexDocument(realDocument)           // estado persistente externo
```

**Como verificar:** remova todas as variáveis de ambiente Azure e rode o teste. Se falhar por motivo diferente de "mock não configurado" ou "variável de ambiente ausente na factory", há chamada real.

---

> **Observação sobre o teste gerado por IA original:**  
> O exemplo do Copilot (`expect(result).toBeDefined()`) é representativo de um padrão comum: IA gera código que compila e não lança exceção, mas não verifica comportamento. Esses testes aumentam o número de linhas cobertas sem aumentar a confiança no sistema. Os três critérios acima foram calibrados para eliminar esse padrão.
