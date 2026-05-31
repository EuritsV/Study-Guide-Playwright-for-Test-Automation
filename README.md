# 🎭 Study Guide: Playwright for Test Automation

> A guide organised for study and sharing.
> Last updated: June 2026.

---

## 📋 Table of Contents

1. [The AAA Pattern (Arrange, Act, Assert)](#1-the-aaa-pattern-arrange-act-assert)
2. [Async and Await](#2-async-and-await)
3. [Page and Context](#3-page-and-context)
4. [Timeouts](#4-timeouts-practical-configuration)
5. [Locators: Best Practices](#5-locators-best-practices)
6. [Aria Snapshot vs Visual Regression](#6-aria-snapshot-vs-visual-regression)
7. [Trace Viewer: Debugging Guide](#7-trace-viewer-debugging-guide)
8. [CSS vs XPath](#8-css-vs-xpath-review)
9. [Best Practices Checklist](#9-best-practices-checklist)
10. [Frequently Asked Questions](#10-frequently-asked-questions)

---

## 1. The AAA Pattern (Arrange, Act, Assert)

Organise each test into three clear phases to improve readability and maintainability:

| Phase | Goal | Example |
|-------|------|---------|
| **Arrange** | Prepare data, state and scenario | `const order = { number: "VLO-97XQOS" }` |
| **Act** | Perform the action under test | `await page.getByRole("button").click()` |
| **Assert** | Verify the expected result | `await expect(...).toBeVisible()` |

> 💡 **Principle:** a readable test is worth more than a "clever" one. Anyone on the team should understand what is being tested.

---

## 2. Async and Await

### Essential rules

```typescript
// ✅ ALWAYS use async on the test function
test("should look up the order", async ({ page }) => {

  // ✅ ALWAYS use await on Playwright methods
  await page.getByRole("textbox").fill("VLO-97XQOS");
  await page.getByRole("button").click();

  // ✅ Assertions are asynchronous too
  await expect(page.getByText("Success")).toBeVisible();
});
```

**Why?** Playwright uses Promises internally to handle browser operations, which are asynchronous by nature.

### What is a Promise? (a simple explanation)

Imagine ordering a coffee at the counter. The barista doesn't stand there waiting — they hand you a **ticket** and go serve other people. That ticket is a **promise**: the coffee isn't ready yet, but it will be. A promise ends one of two ways: **fulfilled** (the coffee is ready) or **rejected** (they ran out of milk — an error).

A `Promise` in code is exactly that: it represents a result that **doesn't exist yet** but is on its way. Since almost everything the browser does (loading, clicking, filling, waiting for text) **takes time**, Playwright uses Promises to represent those operations.

#### Why `async` on the function?

Marking a function `async` says "this function will have to wait for things." You can only use `await` inside an `async` function.

#### Why `await` on actions?

`await` means "wait here before moving on." Without it, the code races ahead to the next line while the click is still happening — and tries to interact with elements that aren't ready yet. The test becomes **flaky**.

#### Why `await` on assertions?

Playwright's assertions retry repeatedly for a few seconds until the condition is met (*auto-wait*) — they're asynchronous too. Without `await`, the check **never actually runs** and the test **passes even if the app is broken** (a false positive). So: `await` on **every** assertion.

---

## 3. Page and Context

### Playwright hierarchy

```
Browser (Chromium/Firefox)
└── BrowserContext (isolated profile: cookies, sessions)
    └── Page (individual tab/window)
```

| Concept | Role | Isolation |
|---------|------|-----------|
| **Page** | Direct interaction with the UI | ✅ Each test gets its own `page` |
| **Context** | Manages navigation state | ✅ Created/destroyed automatically per test |
| **Browser** | The browser instance | ⚠️ Shared across tests (global config) |

> 🎯 **Benefit:** automatic isolation = tests don't interfere with one another.

---

## 4. Timeouts: Practical Configuration

```typescript
// playwright.config.ts
export default defineConfig({
  // GLOBAL timeout for the whole test
  timeout: 60_000, // 60s (default: 30s)

  // Timeout for ASSERTIONS (expect)
  expect: {
    timeout: 5_000, // 5s (default: 5s)
  },

  use: {
    trace: 'on-first-retry', // Generates trace.zip only on failures with retry

    // Timeout for interactive ACTIONS (click, fill, etc.)
    actionTimeout: 5_000, // 5s (default: 0 = inherits from global)

    // Timeout for NAVIGATION (goto, waitForURL)
    navigationTimeout: 10_000, // 10s (default: 30s)
  },
});
```

**Timeout hierarchy:**

```
actionTimeout ≤ navigationTimeout ≤ test timeout
```

> ⚠️ **Tip:** don't bump `expect.timeout` excessively. If the app is slow, the test should fail so it flags performance problems.

---

## 5. Locators: Best Practices

### 🎯 Selection priority (most to least recommended)

1. `getByRole()` + accessible name → ✅ **MOST ROBUST**
2. `getByLabel()`, `getByPlaceholder()`, `getByAltText()`
3. `getByText()` (watch out for repeated text)
4. `getByTestId()` (last resort — coupled to the code)
5. CSS/XPath selectors (avoid where possible)

### Why are accessibility-based locators better?

Accessibility-based locators (like `getByRole`) behave as if a real user were validating the page — especially users who rely on assistive technologies (screen readers, keyboard navigation).

| Benefit | Explanation |
|---------|-------------|
| 🔹 **Resilience** | They don't break when CSS classes or IDs change |
| 🔹 **Accessibility** | They ensure your app is usable by everyone |
| 🔹 **Realism** | They mirror how users actually interact |
| 🔹 **Maintainability** | Fewer adjustments as the UI evolves |

### Practical example

```typescript
// ✅ ROBUST: based on how the user perceives the element
await page.getByRole("button", { name: "Submit order" }).click();

// ❌ FRAGILE: depends on internal implementation (may change)
await page.locator(".btn-primary.submit-order").click();
```

### Using Regex and Filter

```typescript
// Avoids a "strict mode violation" with repeated text
const orderContainer = page
  .getByRole("paragraph")
  .filter({ hasText: /^Order$/ }) // ^ and $ = EXACT match
  .locator(".."); // moves up one level in the DOM
```

---

## 6. Aria Snapshot vs Visual Regression

### Side-by-side comparison

| Characteristic | Aria Snapshot (`toMatchAriaSnapshot`) | Visual Regression (`toHaveScreenshot`) |
|----------------|----------------------------------------|------------------------------------------|
| **What it compares** | Accessibility tree (structure + text + roles) | Screen pixels (rendered image) |
| **Format** | Readable YAML/text | Binary image (PNG) |
| **Detects** | Changes to structure, content, accessibility | Visual changes: colours, layout, fonts |
| **Resistant to** | CSS changes that don't affect accessibility | Nothing visual — any pixel change fails |
| **Updating** | `npx playwright test -u` (updates the YAML) | `npx playwright test -u` (updates the image) |
| **Best for** | Validating content and logical structure | Validating UI/UX, design system, themes |

### When to use each

```typescript
// ✅ Aria Snapshot: "Is the content and structure correct?"
await expect(page.locator('#result')).toMatchAriaSnapshot(`
  - heading "Success" [level=2]
  - paragraph: Order ${order.number} confirmed
`);

// ✅ Visual Regression: "Does the appearance match the design?"
await expect(page).toHaveScreenshot('order-confirmed.png', {
  maxDiffPixels: 100 // tolerance for small variations
});
```

### "Updating the YAML": what does it mean?

It means regenerating the expected structure when you make an intentional change to the interface:

```bash
# 1. The test fails, showing the diff
npx playwright test

# 2. You check whether the change was planned
# Expected: - heading "Success"
# Received: - heading "Order Received"  ← Intentional change?

# 3. If YES, update the snapshot
npx playwright test -u
```

> ⚠️ **Careful:** only update if the change was planned. Never update to "fix" a test that failed because of a real bug.

---

## 7. Trace Viewer: Debugging Guide

### 🔧 How to use it

```bash
# Generate a trace (in CI, use 'on-first-retry' for performance)
npx playwright test --trace on

# Open it locally
npx playwright show-trace trace.zip

# OR use the web version (your data never leaves your machine):
# https://trace.playwright.dev
```

### What does each tab mean?

| Tab | Function | When to use |
|-----|----------|-------------|
| **Call** | Action details: locator, timing, strict mode | Debug why a click/fill failed |
| **Log** | Internal logs: "waiting for element", "scrolling" | Understand why the test is slow |
| **Console** | Browser logs (`console.log`) and test logs | See app JS errors |
| **Network** | HTTP requests: status, headers, body, timing | Debug API, CORS or timeout failures |
| **Snapshots** | DOM before/during/after the action | Check the element's state |
| **Attachments** | Screenshots with a diff slider | Compare visual changes |

### 🎯 Recommended debugging flow

1. Test failed → open the Trace Viewer.
2. Click the failed action in the "Actions" sidebar.
3. Check, in order:
   1. **Call:** is the locator correct?
   2. **Log:** what did Playwright wait for?
   3. **Snapshot:** was the element visible/interactive?
   4. **Console/Network:** was there a JS or API error?
4. Use "Copy selector" in the Snapshot to generate a robust locator.

### Do you need to look at network data?

It depends:

- ✅ **Yes**, if: the test fails on load, the API returns an error, the data doesn't show up in the UI.
- ❌ **No**, if: the problem is clearly an interaction issue (click not registered, wrong locator).

> 💡 **Tip:** double-click a step in the sidebar → the Network tab shows only the requests from that moment.

---

## 8. CSS vs XPath: Review

### ✅ CSS selectors (recommended when needed)

```typescript
page.locator('button.submit')                 // class
page.locator('#search-input')                 // id
page.locator('input[name="email"]')           // attribute
page.locator('div.container > p:first-child')  // hierarchy
page.locator('button:has-text("Submit")')      // Playwright extension
```

### XPath (use with caution — more fragile)

```typescript
page.locator('//button[@class="submit"]')              // class
page.locator('//input[@name="email"]')                 // attribute
page.locator('//div[@id="container"]//p[1]')           // hierarchy
page.locator('//button[text()="Submit"]')              // exact text
page.locator('//button[contains(text(), "Submit")]')   // partial text
```

### Quick comparison

| Criterion | CSS | XPath | getByRole |
|-----------|-----|-------|-----------|
| **Readability** | ✅ Good | ❌ Complex | ✅ Excellent |
| **Performance** | ✅ Fast | ⚠️ Slower | ✅ Optimised |
| **Resilience** | ⚠️ Breaks on class/ID change | ❌ Very fragile | ✅ Accessibility-based |
| **Recommendation** | Use if needed | Avoid | ALWAYS prioritise |

---

## 9. Best Practices Checklist

- [ ] Tests follow the AAA pattern and are readable.
- [ ] Use `getByRole()` + accessible name whenever possible.
- [ ] Avoid `getByTestId()` unless there's no alternative.
- [ ] Timeouts configured according to the app's needs.
- [ ] `trace: 'on-first-retry'` in CI for efficient debugging.
- [ ] Assertions with clear messages (use template strings with data).
- [ ] Isolate test data (factory functions, fixtures).
- [ ] Don't use `page.waitForTimeout()` — prefer Playwright's auto-wait.
- [ ] Review diffs before updating snapshots.
- [ ] Document complex locator decisions.

---

## 10. Frequently Asked Questions

### ❓ "Do accessibility locators behave as if the user were validating the page?"

Yes — and that's exactly the advantage:

```typescript
// When you use:
await page.getByRole("button", { name: "Submit" }).click();

// Playwright:
// 1️⃣ Queries the browser's accessibility tree
// 2️⃣ Finds elements the way a screen reader would
// 3️⃣ Checks that the element is visible, enabled and interactive
// 4️⃣ Simulates the interaction the way a real user would
```

This makes your tests:

- ✅ **More resilient:** they don't break with internal CSS/HTML changes.
- ✅ **More realistic:** they validate the user experience, not just the DOM.
- ✅ **More inclusive:** they ensure your app is accessible.

### ❓ "When should I use `getByTestId`?"

Only when:

- There's no suitable role or accessible text.
- The element is purely decorative/structural.
- You control the code and can guarantee the `data-testid` won't change.

```typescript
// ✅ Legitimate case for getByTestId
await page.getByTestId("modal-close-icon").click();
// Icon with no text and no semantic role, but functional
```

### ❓ "How do I handle dynamic data in snapshots?"

Use interpolation and regex:

```typescript
await expect(page.locator('#result')).toMatchAriaSnapshot(`
  - heading "Order ${order.number}" [level=2]
  - paragraph: Status: ${order.status}
  - paragraph: /\\$ \\d+\\.\\d+,\\d+/   // Regex for a currency value
  - paragraph: /\\d+\\/\\d+\\/\\d+/      // Regex for a date
`);
```

### 💡 A handy analogy

- **CSS/XPath** = looking for someone by describing the clothes they happen to be wearing today.
- **getByRole** = looking for someone by name and role ("John, the manager").

If the person changes clothes, you can still find them by name. If they change roles, then you update the search. This keeps your tests aligned with the real user experience and resistant to code refactors that don't affect functionality.

---

## 📚 Official Resources

- [📖 Locators](https://playwright.dev/docs/locators)
- [📖 Aria Snapshots](https://playwright.dev/docs/aria-snapshots)
- [📖 Trace Viewer](https://playwright.dev/docs/trace-viewer)
- [📖 Test Timeouts](https://playwright.dev/docs/test-timeouts)
- [📖 Best Practices](https://playwright.dev/docs/best-practices)

---

> **Final principle:** test like a real user. Use accessible roles, wait for visible states, and validate what the user sees — not just what's in the DOM. This makes your tests more resilient and aligned with the real experience.

---------------------------------------------------------------------------Portuguese version----------------------------------------------------------

# 🎭 Guia de Estudo: Playwright para Automação de Testes

> Documento organizado para estudo e partilha.
> Última atualização: junho de 2026.

---

## 📋 Índice

1. [Padrão AAA (Arrange, Act, Assert)](#1-padrão-aaa-arrange-act-assert)
2. [Assincronia e Await](#2-assincronia-e-await)
3. [Page e Context](#3-page-e-context)
4. [Timeouts](#4-timeouts-configuração-prática)
5. [Locators: Melhores Práticas](#5-locators-melhores-práticas)
6. [Aria Snapshot vs Visual Regression](#6-aria-snapshot-vs-visual-regression)
7. [Trace Viewer: Guia de Debug](#7-trace-viewer-guia-de-debug)
8. [CSS vs XPath](#8-css-vs-xpath-revisão)
9. [Checklist de Boas Práticas](#9-checklist-de-boas-práticas)
10. [Perguntas Frequentes](#10-perguntas-frequentes)

---

## 1. Padrão AAA (Arrange, Act, Assert)

Organize cada teste em três fases claras, para melhorar a legibilidade e a manutenção:

| Fase | Objetivo | Exemplo |
|------|----------|---------|
| **Arrange** | Preparar dados, estado e cenário | `const order = { number: "VLO-97XQOS" }` |
| **Act** | Executar a ação sob teste | `await page.getByRole("button").click()` |
| **Assert** | Verificar o resultado esperado | `await expect(...).toBeVisible()` |

> 💡 **Princípio:** um teste legível vale mais do que um teste "inteligente". Qualquer pessoa da equipa deve perceber o que está a ser testado.

---

## 2. Assincronia e Await

### Regras essenciais

```typescript
// ✅ Use SEMPRE async na função de teste
test("deve procurar encomenda", async ({ page }) => {

  // ✅ Use SEMPRE await nos métodos do Playwright
  await page.getByRole("textbox").fill("VLO-97XQOS");
  await page.getByRole("button").click();

  // ✅ As asserções também são assíncronas
  await expect(page.getByText("Sucesso")).toBeVisible();
});
```

**Porquê?** O Playwright usa Promises internamente para lidar com operações de navegador, que são assíncronas por natureza.

### O que é uma Promise? (explicação simples)

Imagine que pede um café ao balcão. O empregado não fica parado à espera — dá-lhe um **talão** e vai atender outras pessoas. Esse talão é uma **promessa**: o café ainda não está pronto, mas vai estar. A promessa termina de duas formas: **cumprida** (o café ficou pronto) ou **rejeitada** (acabou o leite — deu erro).

Uma `Promise` em código é exatamente isso: representa um resultado que **ainda não existe**, mas que vai chegar. Como quase tudo o que o navegador faz (carregar, clicar, preencher, esperar por um texto) **demora tempo**, o Playwright usa Promises para representar essas operações.

#### Porquê `async` na função?

Pôr `async` é dizer "esta função vai ter de esperar por coisas". Só dentro de uma função `async` é permitido usar `await`.

#### Porquê `await` nas ações?

`await` significa "espera aqui antes de avançares". Sem ele, o código segue para a linha seguinte enquanto o clique ainda está a acontecer — e tenta interagir com elementos que ainda não estão prontos. O teste fica **instável**.

#### Porquê `await` nas asserções?

As asserções do Playwright tentam repetidamente, durante alguns segundos, até a condição se cumprir (*auto-wait*) — também são assíncronas. Sem `await`, a verificação **nunca chega a ser feita** e o teste **passa mesmo que a aplicação esteja errada** (falso positivo). Por isso: `await` em **todas** as asserções.

---

## 3. Page e Context

### Hierarquia do Playwright

```
Browser (Chromium/Firefox)
└── BrowserContext (perfil isolado: cookies, sessões)
    └── Page (separador/janela individual)
```

| Conceito | Função | Isolamento |
|----------|--------|------------|
| **Page** | Interação direta com a UI | ✅ Cada teste recebe o seu próprio `page` |
| **Context** | Gere o estado de navegação | ✅ Criado/destruído automaticamente por teste |
| **Browser** | Instância do navegador | ⚠️ Partilhado entre testes (configuração global) |

> 🎯 **Vantagem:** isolamento automático = os testes não interferem entre si.

---

## 4. Timeouts: Configuração Prática

```typescript
// playwright.config.ts
export default defineConfig({
  // Timeout GLOBAL do teste inteiro
  timeout: 60_000, // 60s (predefinição: 30s)

  // Timeout para ASSERÇÕES (expect)
  expect: {
    timeout: 5_000, // 5s (predefinição: 5s)
  },

  use: {
    trace: 'on-first-retry', // Gera trace.zip apenas em falhas com retry

    // Timeout para AÇÕES interativas (click, fill, etc.)
    actionTimeout: 5_000, // 5s (predefinição: 0 = herda do global)

    // Timeout para NAVEGAÇÃO (goto, waitForURL)
    navigationTimeout: 10_000, // 10s (predefinição: 30s)
  },
});
```

**Hierarquia de timeouts:**

```
actionTimeout ≤ navigationTimeout ≤ test timeout
```

> ⚠️ **Dica:** não aumente o `expect.timeout` excessivamente. Se a aplicação está lenta, o teste deve falhar para alertar sobre problemas de desempenho.

---

## 5. Locators: Melhores Práticas

### 🎯 Prioridade de seleção (do mais ao menos recomendado)

1. `getByRole()` + nome acessível → ✅ **MAIS ROBUSTO**
2. `getByLabel()`, `getByPlaceholder()`, `getByAltText()`
3. `getByText()` (cuidado com textos repetidos)
4. `getByTestId()` (último recurso — acoplado ao código)
5. Seletores CSS/XPath (evitar sempre que possível)

### Porque é que os locators de acessibilidade são melhores?

Os locators baseados em acessibilidade (como `getByRole`) funcionam como se um utilizador real estivesse a validar a página — em especial os utilizadores que recorrem a tecnologias de apoio (leitores de ecrã, navegação por teclado).

| Benefício | Explicação |
|-----------|------------|
| 🔹 **Resiliência** | Não quebram se classes CSS ou IDs mudarem |
| 🔹 **Acessibilidade** | Garantem que a aplicação é utilizável por todos |
| 🔹 **Realismo** | Simulam a forma como os utilizadores realmente interagem |
| 🔹 **Manutenção** | Menos ajustes quando a UI evolui |

### Exemplo prático

```typescript
// ✅ ROBUSTO: baseado na forma como o utilizador perceciona o elemento
await page.getByRole("button", { name: "Enviar encomenda" }).click();

// ❌ FRÁGIL: depende da implementação interna (pode mudar)
await page.locator(".btn-primary.submit-order").click();
```

### Uso de Regex e Filter

```typescript
// Evita "strict mode violation" com textos repetidos
const containerEncomenda = page
  .getByRole("paragraph")
  .filter({ hasText: /^Encomenda$/ }) // ^ e $ = correspondência EXATA
  .locator(".."); // sobe um nível no DOM
```

---

## 6. Aria Snapshot vs Visual Regression

### Comparação direta

| Característica | Aria Snapshot (`toMatchAriaSnapshot`) | Visual Regression (`toHaveScreenshot`) |
|---------------|----------------------------------------|------------------------------------------|
| **O que compara** | Árvore de acessibilidade (estrutura + texto + roles) | Pixels do ecrã (imagem renderizada) |
| **Formato** | YAML/texto legível | Imagem binária (PNG) |
| **Deteta** | Mudanças na estrutura, conteúdo, acessibilidade | Mudanças visuais: cores, layout, tipos de letra |
| **Resistente a** | Mudanças de CSS que não afetam a acessibilidade | Nada visual — qualquer mudança de pixel falha |
| **Atualização** | `npx playwright test -u` (atualiza o YAML) | `npx playwright test -u` (atualiza a imagem) |
| **Uso ideal** | Validar conteúdo e estrutura lógica | Validar UI/UX, design system, temas |

### Quando usar cada um

```typescript
// ✅ Aria Snapshot: "O conteúdo e a estrutura estão corretos?"
await expect(page.locator('#resultado')).toMatchAriaSnapshot(`
  - heading "Sucesso" [level=2]
  - paragraph: Encomenda ${order.number} confirmada
`);

// ✅ Visual Regression: "A aparência está conforme o design?"
await expect(page).toHaveScreenshot('encomenda-confirmada.png', {
  maxDiffPixels: 100 // tolerância para pequenas variações
});
```

### "Atualizar o YAML": o que significa?

Significa regenerar a estrutura esperada quando se faz uma mudança intencional na interface:

```bash
# 1. O teste falha, a mostrar o diff
npx playwright test

# 2. Verifica-se se a mudança era planeada
# Expected: - heading "Sucesso"
# Received: - heading "Encomenda Recebida"  ← Mudança intencional?

# 3. Se SIM, atualiza-se o snapshot
npx playwright test -u
```

> ⚠️ **Cuidado:** só atualize se a mudança foi planeada. Nunca atualize para "corrigir" um teste que falhou por um bug real.

---

## 7. Trace Viewer: Guia de Debug

### 🔧 Como usar

```bash
# Gerar trace (em CI, use 'on-first-retry' por desempenho)
npx playwright test --trace on

# Abrir localmente
npx playwright show-trace trace.zip

# OU usar a versão web (os dados não saem da sua máquina):
# https://trace.playwright.dev
```

### O que significa cada separador?

| Separador | Função | Quando usar |
|-----------|--------|-------------|
| **Call** | Detalhes da ação: locator, tempo, modo strict | Depurar porque é que um clique/fill falhou |
| **Log** | Logs internos: "waiting for element", "scrolling" | Perceber porque é que o teste está lento |
| **Console** | Logs do navegador (`console.log`) e do teste | Ver erros JS da aplicação |
| **Network** | Pedidos HTTP: estado, headers, body, tempo | Depurar falhas de API, CORS, timeout |
| **Snapshots** | DOM antes/durante/depois da ação | Verificar o estado do elemento |
| **Attachments** | Capturas de ecrã com diff slider | Comparar mudanças visuais |

### 🎯 Fluxo recomendado de debug

1. Teste falhou → abrir o Trace Viewer.
2. Clicar na ação falhada na barra lateral "Actions".
3. Verificar sequencialmente:
   1. **Call:** o locator está correto?
   2. **Log:** o que é que o Playwright esperou?
   3. **Snapshot:** o elemento estava visível/interativo?
   4. **Console/Network:** houve erro de JS ou de API?
4. Usar "Copy selector" no Snapshot para gerar um locator robusto.

### É necessário ver dados da rede?

Depende:

- ✅ **Sim**, se: o teste falha no carregamento, a API devolve erro, os dados não aparecem na UI.
- ❌ **Não**, se: o problema é claramente de interação (clique não registado, locator errado).

> 💡 **Dica:** clique duas vezes num passo na barra lateral → o Network mostra apenas os pedidos daquele momento.

---

## 8. CSS vs XPath: Revisão

### ✅ Seletores CSS (recomendados quando necessário)

```typescript
page.locator('button.submit')                 // classe
page.locator('#search-input')                 // id
page.locator('input[name="email"]')           // atributo
page.locator('div.container > p:first-child')  // hierarquia
page.locator('button:has-text("Enviar")')      // extensão do Playwright
```

### XPath (usar com cautela — mais frágil)

```typescript
page.locator('//button[@class="submit"]')              // classe
page.locator('//input[@name="email"]')                 // atributo
page.locator('//div[@id="container"]//p[1]')           // hierarquia
page.locator('//button[text()="Enviar"]')              // texto exato
page.locator('//button[contains(text(), "Enviar")]')   // texto parcial
```

### Comparação rápida

| Critério | CSS | XPath | getByRole |
|----------|-----|-------|-----------|
| **Legibilidade** | ✅ Boa | ❌ Complexa | ✅ Excelente |
| **Desempenho** | ✅ Rápido | ⚠️ Mais lento | ✅ Otimizado |
| **Resiliência** | ⚠️ Quebra com mudança de classe/ID | ❌ Muito frágil | ✅ Baseado em acessibilidade |
| **Recomendação** | Use se necessário | Evite | Priorize SEMPRE |

---

## 9. Checklist de Boas Práticas

- [ ] Os testes seguem o padrão AAA e são legíveis.
- [ ] Usar `getByRole()` + nome acessível sempre que possível.
- [ ] Evitar `getByTestId()`, a menos que não haja alternativa.
- [ ] Timeouts configurados conforme a necessidade da aplicação.
- [ ] `trace: 'on-first-retry'` em CI, para debug eficiente.
- [ ] Asserções com mensagens claras (usar template strings com dados).
- [ ] Isolar os dados de teste (factory functions, fixtures).
- [ ] Não usar `page.waitForTimeout()` — preferir o auto-wait do Playwright.
- [ ] Rever os diffs antes de atualizar snapshots.
- [ ] Documentar decisões de locators complexos.

---

## 10. Perguntas Frequentes

### ❓ "Os locators de acessibilidade funcionam como se o utilizador estivesse a validar?"

Sim, e é essa exatamente a vantagem:

```typescript
// Quando se usa:
await page.getByRole("button", { name: "Enviar" }).click();

// O Playwright:
// 1️⃣ Consulta a árvore de acessibilidade do navegador
// 2️⃣ Encontra os elementos como faria um leitor de ecrã
// 3️⃣ Verifica se o elemento está visível, ativo e interativo
// 4️⃣ Simula a interação como faria um utilizador real
```

Isto torna os testes:

- ✅ **Mais resilientes:** não quebram com mudanças de CSS/HTML interno.
- ✅ **Mais realistas:** validam a experiência do utilizador, não apenas o DOM.
- ✅ **Mais inclusivos:** garantem que a aplicação é acessível.

### ❓ "Quando usar `getByTestId`?"

Apenas quando:

- Não existe role nem texto acessível adequado.
- O elemento é puramente decorativo/estrutural.
- Controla o código e pode garantir que o `data-testid` não vai mudar.

```typescript
// ✅ Caso legítimo para getByTestId
await page.getByTestId("modal-close-icon").click();
// Ícone sem texto, sem role semântica, mas funcional
```

### ❓ "Como lidar com dados dinâmicos nos snapshots?"

Use interpolação e regex:

```typescript
await expect(page.locator('#resultado')).toMatchAriaSnapshot(`
  - heading "Encomenda ${order.number}" [level=2]
  - paragraph: Estado: ${order.status}
  - paragraph: /R\\$ \\d+\\.\\d+,\\d+/  // Regex para valor monetário
  - paragraph: /\\d+\\/\\d+\\/\\d+/      // Regex para data
`);
```

### 💡 Analogia prática

- **CSS/XPath** = procurar alguém descrevendo a roupa que essa pessoa traz vestida hoje.
- **getByRole** = procurar alguém pelo nome e função ("João, o gerente").

Se a pessoa trocar de roupa, ainda a encontra pelo nome. Se mudar de cargo, aí sim atualiza a procura. Isto deixa os testes alinhados com a experiência real do utilizador e resistentes a refatorações de código que não afetam a funcionalidade.

---

## 📚 Recursos Oficiais

- [📖 Locators](https://playwright.dev/docs/locators)
- [📖 Aria Snapshots](https://playwright.dev/docs/aria-snapshots)
- [📖 Trace Viewer](https://playwright.dev/docs/trace-viewer)
- [📖 Test Timeouts](https://playwright.dev/docs/test-timeouts)
- [📖 Best Practices](https://playwright.dev/docs/best-practices)

---

> **Princípio final:** teste como um utilizador real. Use roles acessíveis, espere por estados visíveis e valide o que o utilizador vê — não apenas o que está no DOM. Isto torna os testes mais resilientes e alinhados com a experiência real.
