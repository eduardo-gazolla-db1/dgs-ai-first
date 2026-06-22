# AGENTS.md — NovaTech Assistant

> Constitution do projeto. Todo agente de IA (Copilot, Claude Code) lê este arquivo antes de gerar qualquer artefato.
> As seções abaixo são preenchidas por papéis diferentes nos exercícios do Cenário 2.

## Project Overview
<!-- TODO (Tech Lead — Ex. 2.1) -->

## Tech Stack & Architecture
<!-- TODO (Tech Lead — Ex. 2.1): inclui regras de gerenciamento de contexto da ADR-0002 -->

## Coding Standards (Tech Lead)
<!-- TODO (Tech Lead — Ex. 2.1) -->

## Product Rules & Guardrails (Product Specialist)
<!-- TODO (Product Specialist — Ex. 2.3) -->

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

## Project Management Rules (Delivery Manager)
<!-- TODO (Delivery Manager — Ex. 2.3) -->

## Build & Deploy
<!-- TODO (Tech Lead — Ex. 2.1) -->
