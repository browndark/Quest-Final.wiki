# 🧪 Estratégia de Testes

> Documentação completa da estratégia de testes do Cinema App - Cobertura, Frameworks e Boas Práticas

---

## 🎯 **Visão Geral**

O Cinema App utiliza uma abordagem **multi-camadas** de testes, seguindo a **Pirâmide de Testes** para garantir qualidade em todos os níveis:

```
                    E2E (10%)
                   /          \
                  /  Integration (30%)
                 /                    \
                /    Unit Tests (60%)  \
               ──────────────────────────
```

---

## 📊 **Status Atual dos Testes**

### **Resumo Geral**

| Framework | Testes | Passando | Falhando | Cobertura | Status |
|-----------|--------|----------|----------|-----------|--------|
| **Jest** | 61 | 61 (100%) | 0 | 94.16% | ✅ Excelente |
| **Cypress** | 23 | 16 (70%) | 7 | Parcial | ⚠️ Requer atenção |
| **Postman** | 18 | 5 (28%) | 13 | N/A | ⚠️ Requer atenção |
| **Robot Framework** | 5 | 5 (100%) | 0 | N/A | ✅ Excelente |
| **Playwright** | 3 | 3 (100%) | 0 | N/A | ✅ Excelente |

**Total:** 110 testes automatizados

---

## 🃏 **Jest - Testes Unitários e Integração**

### **Características**

- ✅ **61 testes** passando (100%)
- ✅ **94.16% de cobertura** de código
- ✅ Testes de **unit** e **integration**
- ✅ Validação de **formatação** e **API**

### **Estrutura de Testes**

```
Jest-test/
├── tests/
│   ├── sum.test.js           # Testes básicos de função
│   ├── formatting.test.js    # Validação de formatação
│   ├── validation.test.js    # Testes de validação
│   └── api.test.js           # Testes de endpoints
├── src/
│   └── utils/                # Código testado
├── coverage/                 # Relatórios de cobertura
│   ├── lcov-report/
│   │   └── index.html       # Visualização HTML
│   ├── clover.xml
│   └── lcov.info
└── package.json
```

### **Executando Testes Jest**

```bash
cd Jest-test

# Executar todos os testes
npm test

# Executar com cobertura
npm run test:coverage

# Executar em modo watch
npm run test:watch

# Executar teste específico
npm test -- sum.test.js
```

### **Relatório de Cobertura**

```bash
# Abrir relatório HTML
start coverage/lcov-report/index.html  # Windows
open coverage/lcov-report/index.html   # macOS
xdg-open coverage/lcov-report/index.html # Linux
```

**Métricas de Cobertura:**
- ✅ **Statements:** 94.16%
- ✅ **Branches:** 92.31%
- ✅ **Functions:** 96.55%
- ✅ **Lines:** 94.16%

### **Exemplos de Testes**

**Teste de Função:**
```javascript
describe('sum function', () => {
  test('adds 1 + 2 to equal 3', () => {
    expect(sum(1, 2)).toBe(3);
  });

  test('handles negative numbers', () => {
    expect(sum(-1, -1)).toBe(-2);
  });
});
```

**Teste de API:**
```javascript
describe('API Endpoints', () => {
  test('GET /api/v1/movies returns movies list', async () => {
    const response = await request(app).get('/api/v1/movies');
    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty('movies');
  });
});
```

---

## 🌲 **Cypress - Testes E2E Frontend**

### **Características**

- ⚠️ **23 testes** (16 passando, 7 falhando)
- ⚠️ **70% taxa de sucesso**
- 🔍 Testes de **UI** e **fluxos de usuário**
- 📸 Screenshots e vídeos de falhas

### **Estrutura de Testes**

```
Cypress-test/
├── cypress/
│   ├── e2e/                  # Testes E2E
│   │   ├── home.cy.js
│   │   ├── login.cy.js
│   │   ├── movies.cy.js
│   │   └── reservations.cy.js
│   ├── fixtures/             # Dados de teste
│   ├── support/              # Comandos customizados
│   └── screenshots/          # Capturas de tela
├── cypress.config.js
└── package.json
```

### **Executando Testes Cypress**

```bash
cd Cypress-test

# Abrir interface gráfica
npm run cypress:open

# Executar em modo headless
npm run cypress:run

# Executar teste específico
npx cypress run --spec "cypress/e2e/login.cy.js"

# Executar em browser específico
npx cypress run --browser chrome
```

### **Issues Conhecidas** (7 testes falhando)

Ver arquivo [issues](../issues) para detalhes completos:

- **Issue #001:** Login - Timeout no formulário
- **Issue #002:** Reservas - Seletor de assento não carrega
- **Issue #003:** Filmes - Card não exibe imagem
- **Issue #004:** Admin - Botão de exclusão não responde
- **Issue #005:** Navegação - Menu mobile não abre
- **Issue #006:** Checkout - Erro ao processar pagamento
- **Issue #007:** Profile - Foto de perfil não salva

---

## 📮 **Postman/Newman - Testes de API**

### **Características**

- 🔴 **18 testes** (5 passando, 13 falhando)
- 🔴 **28% taxa de sucesso** - Crítico
- 🌐 Testes de **backend** e **frontend** APIs
- 📊 Relatórios Newman JSON

### **Estrutura**

```
postman-test/
├── postman-back/
│   ├── test-back.postman_collection.json
│   └── issues.md
├── postman-front/
│   ├── test-front.postman_collection.json
│   └── issues.md
├── reports/
│   ├── newman-back-report.json
│   └── newman-front-report.json
└── scripts/
    ├── run-postman.ps1
    └── parse-newman-and-update-readme.js
```

### **Executando Testes Postman**

```bash
cd postman-test

# Executar script PowerShell (Windows)
.\scripts\run-postman.ps1

# Executar manualmente com Newman
newman run postman-back/test-back.postman_collection.json -r json,cli

# Executar com environment
newman run collection.json -e environment.json
```

### **Issues Catalogadas** (13 falhas)

**Backend (Issue #018):**
- **Erro:** Login retorna 401 Unauthorized
- **Endpoint:** POST `/api/v1/auth/login`
- **Causa:** Credenciais inválidas ou banco não sincronizado
- **Prioridade:** 🔴 Crítica

**Frontend (Issue #019):**
- **Erro:** ECONNREFUSED ao conectar API
- **Endpoint:** GET `/api/v1/movies`
- **Causa:** Backend não está rodando ou porta incorreta
- **Prioridade:** 🔴 Crítica

Ver [Postman Tests](Postman-Tests.md) e [Issues](Issues.md) para detalhes.

---

## 🤖 **Robot Framework - Testes de Aceitação**

### **Características**

- ✅ **5 testes** (100% passando)
- 🎯 **Smoke tests** de funcionalidades críticas
- 📝 Relatórios HTML detalhados
- 🌐 Suporta **API** e **UI** testing

### **Estrutura**

```
robot-tests/
├── api/
│   └── api_smoke.robot       # Testes de API
├── ui/
│   ├── ui_smoke.robot        # Testes de UI
│   └── check_base.robot      # Verificações básicas
├── resources/
│   ├── keywords_api.resource # Keywords de API
│   ├── keywords_ui.resource  # Keywords de UI
│   └── variables.resource    # Variáveis globais
└── reports/
    ├── report.html           # Relatório principal
    ├── log.html              # Log detalhado
    └── output.xml            # Saída XML
```

### **Configuração**

```robot
*** Variables ***
${BASE_API}      http://localhost:3000/api/v1
${BROWSER}       chromium
${TIMEOUT}       10s
```

### **Executando Testes Robot**

```bash
cd robot-tests

# Executar testes de API
robot -d reports/api api/api_smoke.robot

# Executar testes de UI
robot -d reports/ui ui/ui_smoke.robot

# Executar todos os testes
robot -d reports .

# Abrir relatório
start reports/report.html  # Windows
```

### **Exemplo de Teste**

```robot
*** Test Cases ***
Health Check API Should Return 200
    [Documentation]    Verifica se o endpoint de health check está respondendo
    [Tags]    smoke    api
    ${response}=    GET    ${BASE_API}/health
    Status Should Be    200
    Should Contain    ${response.json()}[status]    healthy
```

Ver [Robot Tests](Robot-Tests.md) para detalhes completos.

---

## 🎭 **Playwright - Testes E2E Multi-Browser**

### **Características**

- ✅ **3 testes** (100% passando)
- 🌐 Suporte para **Chromium, Firefox, WebKit**
- 📸 Screenshots e trace automáticos
- ⚡ Execução paralela

### **Estrutura**

```
playwright-tests/
├── tests/
│   └── home.spec.js
├── playwright.config.js
├── playwright-report/
└── test-results/
```

### **Executando Testes Playwright**

```bash
cd playwright-tests

# Executar todos os testes
npm test

# Executar em modo UI
npx playwright test --ui

# Executar em browser específico
npx playwright test --project=chromium

# Ver relatório
npx playwright show-report
```

Ver [Playwright Tests](Playwright-Tests.md) para detalhes.

---

## 📋 **Estratégia de Execução**

### **Execução Local**

```bash
# 1. Inicie o backend
cd cinema-challenge-back
npm start

# 2. Inicie o frontend (em outro terminal)
cd cinema-challenge-front
npm run dev

# 3. Execute os testes
cd Jest-test && npm test           # Testes unitários
cd Cypress-test && npm run cypress:run  # E2E frontend
cd robot-tests && robot -d reports .    # Smoke tests
cd postman-test && .\scripts\run-postman.ps1  # API tests
```

### **CI/CD Pipeline** (Futuro)

```yaml
# .github/workflows/tests.yml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Install dependencies
        run: npm install
      - name: Run Jest
        run: cd Jest-test && npm test
      - name: Run Cypress
        run: cd Cypress-test && npm run cypress:run
      - name: Upload coverage
        uses: codecov/codecov-action@v2
```

---

## 🎯 **Metas de Qualidade**

### **Metas Alcançadas**

- ✅ Jest: 94.16% de cobertura (meta: 90%+)
- ✅ Robot Framework: 100% dos smoke tests passando
- ✅ Playwright: 100% dos testes E2E passando
- ✅ Cypress: 70% dos testes passando (em melhoria contínua)
- ✅ Documentação completa de todas as issues

### **Próximas Melhorias**

- 🎯 Cypress: aumentar para 90% de testes passando
- 🎯 Postman: resolver issues de autenticação e conexão
- 🎯 Adicionar testes de performance (K6)
- 🎯 Implementar CI/CD com GitHub Actions

---

## 📊 **Relatórios e Métricas**

### **Locais dos Relatórios**

| Framework | Relatório | Localização |
|-----------|-----------|-------------|
| **Jest** | HTML Coverage | `Jest-test/coverage/lcov-report/index.html` |
| **Cypress** | Screenshots/Videos | `Cypress-test/cypress/screenshots/` |
| **Postman** | Newman JSON | `postman-test/reports/newman-*.json` |
| **Robot** | HTML Report | `robot-tests/reports/report.html` |
| **Playwright** | HTML Report | `playwright-tests/playwright-report/` |

### **Dashboards** (Futuro)

- Allure Reports
- SonarQube
- Codecov

---

## 🐛 **Processo de Bugs**

### **Fluxo de Issues**

```
1. Teste falha
   ↓
2. Capturar evidência (screenshot, log)
   ↓
3. Documentar no arquivo `issues`
   ↓
4. Priorizar (Critical/Medium/Low)
   ↓
5. Criar issue no GitHub
   ↓
6. Desenvolver fix
   ↓
7. Validar com teste
   ↓
8. Marcar como resolvido
```

Ver [Issues Catalogadas](Issues.md) para lista completa.

---

## 🔧 **Boas Práticas**

### **Escrevendo Testes**

✅ **DO:**
- Testes independentes (não dependem uns dos outros)
- Nomes descritivos e claros
- Arrange-Act-Assert pattern
- Mock de dependências externas
- Cleanup após cada teste

❌ **DON'T:**
- Testes flaky (resultados inconsistentes)
- Hard-coded values (use fixtures/variáveis)
- Testes muito longos (quebrar em menores)
- Ignorar testes falhando
- Testar implementação (testar comportamento)

### **Manutenção**

- 🔄 Executar testes antes de cada commit
- 📊 Revisar relatórios de cobertura semanalmente
- 🐛 Priorizar correção de testes falhando
- 📝 Documentar novos testes
- 🧹 Remover testes obsoletos

---

## 📚 **Recursos e Ferramentas**

### **Documentação Oficial**

- [Jest](https://jestjs.io/)
- [Cypress](https://www.cypress.io/)
- [Robot Framework](https://robotframework.org/)
- [Playwright](https://playwright.dev/)
- [Postman/Newman](https://www.postman.com/)

### **Ferramentas Auxiliares**

- **faker.js:** Geração de dados de teste
- **supertest:** Testes de API HTTP
- **testing-library:** Testes de componentes React
- **nock:** Mock de requisições HTTP

---

## 📖 **Documentos Relacionados**

- [Jest Tests Details](Jest-Tests.md)
- [Cypress Tests Details](Cypress-Tests.md)
- [Postman Tests Details](Postman-Tests.md)
- [Robot Tests Details](Robot-Tests.md)
- [Issues Catalog](Issues.md)
- [Troubleshooting](Troubleshooting.md)


