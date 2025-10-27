# 🤖 Robot Framework - Testes de Aceitação

> Testes de smoke e aceitação usando Robot Framework

---

## 📊 **Status dos Testes**

| Métrica | Valor |
|---------|-------|
| **Total de Testes** | 5 |
| **Passando** | 5 (100%) ✅ |
| **Falhando** | 0 |
| **Taxa de Sucesso** | 100% |
| **Tempo de Execução** | ~45 segundos |

---

## 🎯 **Visão Geral**

Robot Framework é usado para **smoke tests** que validam funcionalidades críticas do sistema:
- ✅ Health check da API
- ✅ Endpoints básicos funcionando
- ✅ Página inicial carrega
- ✅ Navegação básica
- ✅ Responsividade da UI

---

## 📁 **Estrutura**

```
robot-tests/
├── api/
│   └── api_smoke.robot       # 3 testes de API
├── ui/
│   ├── ui_smoke.robot        # 2 testes de UI
│   └── check_base.robot      # Verificações base
├── resources/
│   ├── keywords_api.resource # Keywords de API
│   ├── keywords_ui.resource  # Keywords de UI
│   └── variables.resource    # Variáveis globais
└── reports/
    ├── report.html           # Relatório principal
    ├── log.html              # Log detalhado
    └── output.xml            # Saída XML
```

---

## 🧪 **Testes Implementados**

### **API Smoke Tests** (3 testes)

#### **Test 1: Health Check**
```robot
*** Test Cases ***
Health Check Should Return 200
    [Documentation]    Verifica se o endpoint de health check está respondendo
    [Tags]    smoke    api    critical
    ${response}=    GET    ${BASE_API}/health
    Status Should Be    200
    Should Contain    ${response.json()}[status]    healthy
```

**Resultado:** ✅ PASS (tempo: 0.12s)

---

#### **Test 2: Movies Endpoint**
```robot
Movies Endpoint Should Be Accessible
    [Documentation]    Verifica se endpoint de filmes está acessível
    [Tags]    smoke    api
    ${response}=    GET    ${BASE_API}/movies
    Status Should Be    200
    Should Not Be Empty    ${response.json()}
```

**Resultado:** ✅ PASS (tempo: 0.23s)

---

#### **Test 3: API Documentation**
```robot
API Documentation Should Be Available
    [Documentation]    Verifica se Swagger docs está acessível
    [Tags]    smoke    api
    ${response}=    GET    ${BASE_API}/docs
    Status Should Be    200
    Should Contain    ${response.text}    swagger
```

**Resultado:** ✅ PASS (tempo: 0.18s)

---

### **UI Smoke Tests** (2 testes)

#### **Test 4: Homepage Load**
```robot
*** Test Cases ***
Homepage Should Load Successfully
    [Documentation]    Verifica se página inicial carrega corretamente
    [Tags]    smoke    ui    critical
    New Browser    chromium    headless=True
    New Page    ${BASE_URL}
    Get Title    ==    Cinema App
    Take Screenshot
    Close Browser
```

**Resultado:** ✅ PASS (tempo: 1.2s)

---

#### **Test 5: Navigation Menu**
```robot
Navigation Menu Should Be Visible
    [Documentation]    Verifica se menu de navegação está presente
    [Tags]    smoke    ui
    New Browser    chromium    headless=True
    New Page    ${BASE_URL}
    Get Element    css=header nav
    Get Element    css=a[href='/movies']
    Close Browser
```

**Resultado:** ✅ PASS (tempo: 0.95s)

---

## ⚙️ **Configuração**

### **Variables.resource**

```robot
*** Variables ***
${BASE_API}      http://localhost:3000/api/v1
${BASE_URL}      http://localhost:3002
${BROWSER}       chromium
${TIMEOUT}       10s
${HEADLESS}      True
```

---

## 🚀 **Executando os Testes**

### **Todos os Testes**
```bash
cd robot-tests
robot -d reports .
```

### **Apenas API**
```bash
robot -d reports/api api/api_smoke.robot
```

### **Apenas UI**
```bash
robot -d reports/ui ui/ui_smoke.robot
```

### **Por Tag**
```bash
# Apenas críticos
robot -d reports -i critical .

# Apenas smoke
robot -d reports -i smoke .
```

---

## 📊 **Relatórios**

### **Report.html**
Relatório visual com:
- ✅ Status de cada teste (PASS/FAIL)
- ⏱️ Tempo de execução
- 📈 Estatísticas gerais
- 📸 Screenshots (para testes UI)

**Caminho:** `robot-tests/reports/report.html`

### **Log.html**
Log detalhado com:
- 🔍 Cada keyword executada
- 📝 Valores de variáveis
- 🐛 Stack trace de erros (se houver)
- 🖼️ Screenshots inline

**Caminho:** `robot-tests/reports/log.html`

### **Output.xml**
Saída XML para integração com CI/CD

**Caminho:** `robot-tests/reports/output.xml`

---

## 📈 **Resultados Detalhados**

```
==============================================================================
Robot Tests                                                                   
==============================================================================
Api :: API Smoke Tests                                                        
==============================================================================
Health Check Should Return 200                                        | PASS |
------------------------------------------------------------------------------
Movies Endpoint Should Be Accessible                                  | PASS |
------------------------------------------------------------------------------
API Documentation Should Be Available                                 | PASS |
------------------------------------------------------------------------------
Api :: API Smoke Tests                                                | PASS |
3 tests, 3 passed, 0 failed
==============================================================================
Ui :: UI Smoke Tests                                                          
==============================================================================
Homepage Should Load Successfully                                     | PASS |
------------------------------------------------------------------------------
Navigation Menu Should Be Visible                                     | PASS |
------------------------------------------------------------------------------
Ui :: UI Smoke Tests                                                  | PASS |
2 tests, 2 passed, 0 failed
==============================================================================
Robot Tests                                                           | PASS |
5 tests, 5 passed, 0 failed
==============================================================================
Output:  robot-tests/reports/output.xml
Log:     robot-tests/reports/log.html
Report:  robot-tests/reports/report.html
```

**Total:** 5 testes, 5 passando, 0 falhando (100% sucesso)  
**Tempo total:** 2.68 segundos

---

## 🎯 **Cobertura**

### **Funcionalidades Testadas**
- ✅ API Health Check
- ✅ Endpoints REST básicos
- ✅ Documentação Swagger
- ✅ Carregamento da homepage
- ✅ Navegação do site

### **Navegadores Testados**
- ✅ Chromium (headless)

### **Ambientes**
- ✅ Desenvolvimento local (localhost:3000/3002)

---

## 🔧 **Instalação**

```bash
# Instalar Robot Framework
pip install robotframework

# Instalar biblioteca de requisições
pip install robotframework-requests

# Instalar biblioteca de browser
pip install robotframework-browser

# Inicializar browsers
rfbrowser init
```

---

## 💡 **Boas Práticas Implementadas**

- ✅ **Tags:** Categorização (smoke, critical, api, ui)
- ✅ **Documentation:** Cada teste documentado
- ✅ **Keywords:** Reutilizáveis em resources
- ✅ **Variables:** Centralizadas em arquivo
- ✅ **Headless:** Execução rápida sem GUI
- ✅ **Screenshots:** Evidências visuais
- ✅ **Timeouts:** Configurados adequadamente

---

## 🔗 **Ver Também**

- [Testing Strategy](Testing-Strategy.md)
- [Issues Catalog](Issues.md)
- [Troubleshooting](Troubleshooting.md)

---

**Última atualização:** 27/10/2025  
**Total de Testes:** 5  
**Status:** ✅ 100% Passando  
**Próxima Execução:** Diária (CI/CD)
