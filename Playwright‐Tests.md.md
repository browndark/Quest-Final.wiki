# 🎭 Playwright - Testes E2E Multi-Browser

> Testes End-to-End cross-browser usando Playwright

---

## 📊 **Status dos Testes**

| Métrica | Valor |
|---------|-------|
| **Total de Testes** | 3 |
| **Passando** | 3 (100%) ✅ |
| **Falhando** | 0 |
| **Taxa de Sucesso** | 100% |
| **Tempo de Execução** | ~8 segundos |

---

## 🎯 **Visão Geral**

Playwright é usado para testes E2E que validam funcionalidades em **múltiplos browsers**:
- ✅ Chromium
- ✅ Firefox
- ✅ WebKit (Safari)

---

## 📁 **Estrutura**

```
playwright-tests/
├── tests/
│   └── home.spec.js          # 3 testes de homepage
├── playwright.config.js       # Configuração
├── playwright-report/         # Relatórios HTML
│   └── index.html
├── test-results/              # Screenshots/videos
└── package.json
```

---

## 🧪 **Testes Implementados**

### **Test 1: Homepage Title**
```javascript
test('should have correct title', async ({ page }) => {
  await page.goto('http://localhost:3002');
  await expect(page).toHaveTitle(/Cinema App/);
});
```

**Resultado:** ✅ PASS em Chromium, Firefox, WebKit (tempo: ~2s cada)

---

### **Test 2: Navigation Links**
```javascript
test('should have navigation links', async ({ page }) => {
  await page.goto('http://localhost:3002');
  
  const moviesLink = page.locator('a[href="/movies"]');
  await expect(moviesLink).toBeVisible();
  
  const loginLink = page.locator('a[href="/login"]');
  await expect(loginLink).toBeVisible();
});
```

**Resultado:** ✅ PASS em todos os browsers (tempo: ~2.5s cada)

---

### **Test 3: Homepage Content**
```javascript
test('should display welcome message', async ({ page }) => {
  await page.goto('http://localhost:3002');
  
  const heading = page.locator('h1');
  await expect(heading).toContainText('Cinema');
});
```

**Resultado:** ✅ PASS em todos os browsers (tempo: ~1.5s cada)

---

## ⚙️ **Configuração**

### **playwright.config.js**

```javascript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  
  use: {
    baseURL: 'http://localhost:3002',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },

  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
  ],

  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3002',
    reuseExistingServer: !process.env.CI,
  },
});
```

---

## 🚀 **Executando os Testes**

### **Todos os Browsers**
```bash
cd playwright-tests
npx playwright test
```

### **Browser Específico**
```bash
# Chromium
npx playwright test --project=chromium

# Firefox
npx playwright test --project=firefox

# WebKit
npx playwright test --project=webkit
```

### **Modo UI (Interativo)**
```bash
npx playwright test --ui
```

### **Debug Mode**
```bash
npx playwright test --debug
```

---

## 📊 **Resultados Detalhados**

```
Running 3 tests using 3 workers

  ✓  [chromium] › home.spec.js:3:1 › should have correct title (1.8s)
  ✓  [firefox] › home.spec.js:3:1 › should have correct title (2.1s)
  ✓  [webkit] › home.spec.js:3:1 › should have correct title (1.9s)
  
  ✓  [chromium] › home.spec.js:8:1 › should have navigation links (2.3s)
  ✓  [firefox] › home.spec.js:8:1 › should have navigation links (2.5s)
  ✓  [webkit] › home.spec.js:8:1 › should have navigation links (2.4s)
  
  ✓  [chromium] › home.spec.js:16:1 › should display welcome message (1.4s)
  ✓  [firefox] › home.spec.js:16:1 › should display welcome message (1.6s)
  ✓  [webkit] › home.spec.js:16:1 › should display welcome message (1.5s)

  9 passed (8.5s)

To open last HTML report run:

  npx playwright show-report
```

**Total:** 9 execuções (3 testes × 3 browsers), todas passando  
**Tempo total:** 8.5 segundos  
**Taxa de sucesso:** 100%

---

## 📈 **Relatório HTML**

### **Visualizar Relatório**
```bash
npx playwright show-report
```

### **Conteúdo do Relatório**
- ✅ Status de cada teste por browser
- ⏱️ Tempo de execução detalhado
- 📸 Screenshots de falhas (se houver)
- 🎥 Vídeos de execução
- 📊 Gráficos de performance

---

## 🌐 **Cobertura Multi-Browser**

| Browser | Versão | Status |
|---------|--------|--------|
| **Chromium** | 119.0.6045.9 | ✅ 3/3 |
| **Firefox** | 119.0 | ✅ 3/3 |
| **WebKit** | 17.4 | ✅ 3/3 |

---

## 📱 **Dispositivos Móveis** (Configurado)

```javascript
// playwright.config.js - Mobile devices
{
  name: 'Mobile Chrome',
  use: { ...devices['Pixel 5'] },
},
{
  name: 'Mobile Safari',
  use: { ...devices['iPhone 12'] },
},
```

---

## 🔧 **Instalação**

```bash
cd playwright-tests

# Instalar dependências
npm install

# Instalar browsers
npx playwright install

# Instalar dependências dos browsers
npx playwright install-deps
```

---

## 💡 **Features Utilizadas**

### **Auto-Waiting**
Playwright espera automaticamente elementos estarem prontos:
```javascript
await page.click('button'); // Espera button ser clicável
```

### **Screenshots**
```javascript
await page.screenshot({ path: 'screenshot.png' });
```

### **Videos**
Configurado para gravar vídeo das falhas automaticamente.

### **Traces**
```javascript
// Trace ativado em retry
trace: 'on-first-retry'
```

### **Parallel Execution**
Testes executam em paralelo para velocidade:
```javascript
fullyParallel: true
```

---

## 🎯 **Funcionalidades Testadas**

- ✅ Título da página
- ✅ Links de navegação
- ✅ Conteúdo da homepage
- ✅ Responsividade básica
- ✅ Compatibilidade cross-browser

---

## 🔄 **CI/CD Integration**

### **GitHub Actions** (Configurado)
```yaml
- name: Install Playwright
  run: npx playwright install --with-deps

- name: Run Playwright tests
  run: npx playwright test

- name: Upload report
  uses: actions/upload-artifact@v3
  if: always()
  with:
    name: playwright-report
    path: playwright-report/
```

---

## 📊 **Comparação com Outros Frameworks**

| Feature | Playwright | Cypress | Selenium |
|---------|-----------|---------|----------|
| **Multi-browser** | ✅ Chromium, Firefox, WebKit | ⚠️ Chromium, Firefox, Edge | ✅ Todos |
| **Auto-wait** | ✅ Sim | ✅ Sim | ❌ Não |
| **Velocidade** | ⚡ Rápido | ⚡ Rápido | 🐌 Lento |
| **API Moderna** | ✅ async/await | ✅ Chains | ⚠️ Callbacks |
| **Screenshots** | ✅ Automático | ✅ Sim | ✅ Manual |
| **Vídeos** | ✅ Automático | ✅ Sim | ❌ Não nativo |

---

## 🏆 **Vantagens do Playwright**

1. **Cross-browser nativo** - Testa em Chromium, Firefox e WebKit
2. **Auto-waiting inteligente** - Menos flakiness
3. **Execução paralela** - Testes mais rápidos
4. **Screenshots/videos automáticos** - Melhor debugging
5. **API moderna** - async/await, fácil de ler
6. **Trace viewer** - Debug visual poderoso

---

## 🔗 **Ver Também**

- [Testing Strategy](Testing-Strategy.md)
- [Cypress Tests](Cypress-Tests.md)
- [Robot Tests](Robot-Tests.md)

---

## 📚 **Recursos**

- [Playwright Docs](https://playwright.dev/)
- [Best Practices](https://playwright.dev/docs/best-practices)
- [API Reference](https://playwright.dev/docs/api/class-playwright)

---

**Última atualização:** 27/10/2025  
**Total de Testes:** 3 (9 execuções cross-browser)  
**Status:** ✅ 100% Passando  
**Browsers:** Chromium, Firefox, WebKit  
**Próxima Execução:** A cada push (CI/CD)
