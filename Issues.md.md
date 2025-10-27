# 🐛 Issues Catalogadas

> Catálogo completo de issues identificadas através de testes automatizados

---

## 📊 **Resumo Executivo**

| Prioridade | Quantidade | Frameworks Relacionados |
|------------|------------|------------------------|
| 🔴 **Crítica** | 5 | Cypress, Postman, Code Review |
| 🟡 **Média** | 5 | Cypress, Manual |
| 🟢 **Baixa** | 2 | Cypress |
| **TOTAL** | **12** | - |

**Nota:** Jest (61 testes), Robot Framework (5 testes) e Playwright (3 testes) estão com 100% de aprovação.

---

## 🔴 **Issues Críticas** (6)

### **Issue #001: Login - Timeout no formulário**
- **Framework:** Cypress
- **Severidade:** 🔴 Crítica
- **Status:** 🔄 Aberta
- **Teste:** `login.cy.js - should login with valid credentials`
- **Descrição:** O formulário de login apresenta timeout ao tentar submeter credenciais válidas
- **Erro:** 
  ```
  Timed out retrying after 4000ms: Expected to find element: '.login-success',
  but never found it.
  ```
- **Passos para Reproduzir:**
  1. Acessar `/login`
  2. Preencher email e senha válidos
  3. Clicar em "Entrar"
  4. Timeout ao aguardar redirecionamento
- **Impacto:** Usuários não conseguem fazer login
- **Solução Proposta:** Verificar estado de autenticação e tempo de resposta da API
- **Arquivos Relacionados:** `cinema-challenge-front/src/pages/Login.jsx`

---

### **Issue #002: Reservas - Seletor de assento não carrega**
- **Framework:** Cypress
- **Severidade:** 🔴 Crítica
- **Status:** 🔄 Aberta
- **Teste:** `reservations.cy.js - should select seats`
- **Descrição:** O componente de seleção de assentos não renderiza na página de reserva
- **Erro:**
  ```
  AssertionError: Timed out retrying: expected '<div>' to have class 'seat-selector'
  ```
- **Passos para Reproduzir:**
  1. Fazer login
  2. Selecionar um filme
  3. Escolher uma sessão
  4. Componente de assentos não aparece
- **Impacto:** Impossível realizar reservas
- **Solução Proposta:** Verificar carregamento assíncrono e API de sessões
- **Arquivos Relacionados:** `cinema-challenge-front/src/components/SeatSelector/`

---

### **Issue #003: Filmes - Card não exibe imagem**
- **Framework:** Cypress
- **Severidade:** 🔴 Crítica
- **Status:** 🔄 Aberta
- **Teste:** `movies.cy.js - should display movie posters`
- **Descrição:** Posters dos filmes não são exibidos nos cards da listagem
- **Erro:**
  ```
  AssertionError: expected <img> to have attribute 'src' matching '/assets/',
  but the attribute was ''
  ```
- **Passos para Reproduzir:**
  1. Acessar página de filmes
  2. Observar cards sem imagens
- **Impacto:** UX ruim, usuários não visualizam filmes adequadamente
- **Solução Proposta:** Verificar URL dos posters e fallback para imagem padrão
- **Arquivos Relacionados:** `cinema-challenge-front/src/components/MovieCard/`

---

### **Issue #004: Admin - Botão de exclusão não responde**
- **Framework:** Cypress
- **Severidade:** 🔴 Crítica
- **Status:** 🔄 Aberta
- **Teste:** `admin.cy.js - should delete movie`
- **Descrição:** Botão de exclusão de filmes no painel admin não executa ação
- **Erro:**
  ```
  CypressError: cy.click() failed because this element is detached from the DOM.
  ```
- **Passos para Reproduzir:**
  1. Login como admin
  2. Acessar painel de filmes
  3. Clicar em "Excluir" em um filme
  4. Nada acontece
- **Impacto:** Admins não conseguem gerenciar catálogo
- **Solução Proposta:** Verificar event handler e confirmação de exclusão
- **Arquivos Relacionados:** `cinema-challenge-front/src/pages/Admin/Movies.jsx`

---

### **Issue #018: Postman Backend - Login 401 Unauthorized**
- **Framework:** Postman/Newman
- **Severidade:** 🔴 Crítica
- **Status:** 🔄 Aberta
- **Collection:** `postman-back/test-back.postman_collection.json`
- **Request:** `POST /api/v1/auth/login`
- **Descrição:** Endpoint de login retorna 401 mesmo com credenciais válidas
- **Erro:**
  ```json
  {
    "status": 401,
    "message": "Invalid credentials"
  }
  ```
- **Body Enviado:**
  ```json
  {
    "email": "admin@cinema.com",
    "password": "admin123"
  }
  ```
- **Resposta Esperada:** Status 200 com token JWT
- **Impacto:** API de autenticação não funcional
- **Possíveis Causas:**
  - Banco de dados não sincronizado
  - Senha não hasheada corretamente
  - Usuário admin não existe
- **Solução Proposta:** 
  1. Verificar seed do banco de dados
  2. Validar hash de senha (bcrypt)
  3. Criar usuário admin via script
- **Arquivos Relacionados:** 
  - `cinema-challenge-back/src/controllers/authController.js`
  - `cinema-challenge-back/src/models/User.js`

---

### **Issue #019: Postman Frontend - ECONNREFUSED**
- **Framework:** Postman/Newman
- **Severidade:** 🔴 Crítica
- **Status:** 🔄 Aberta
- **Collection:** `postman-front/test-front.postman_collection.json`
- **Request:** `GET /api/v1/movies`
- **Descrição:** Requisições ao backend retornam erro de conexão recusada
- **Erro:**
  ```
  Error: connect ECONNREFUSED 127.0.0.1:5000
  ```
- **Impacto:** Frontend não consegue comunicar com backend
- **Possíveis Causas:**
  - Backend não está rodando
  - Porta incorreta (esperada 5000, rodando em 3000)
  - CORS bloqueando requisições
  - Firewall/antivírus
- **Solução Proposta:**
  1. Garantir backend rodando: `cd cinema-challenge-back && npm start`
  2. Verificar porta configurada no `.env`
  3. Atualizar variável de ambiente do Postman
  4. Verificar CORS no backend
- **Arquivos Relacionados:**
  - `cinema-challenge-back/.env`
  - `cinema-challenge-back/src/index.js`
  - `postman-front/test-front` (environment)

---

## 🟡 **Issues Médias** (4)

### **Issue #005: Navegação - Menu mobile não abre**
- **Framework:** Cypress
- **Severidade:** 🟡 Média
- **Status:** 🔄 Aberta
- **Teste:** `navigation.cy.js - mobile menu`
- **Descrição:** Menu hamburger em dispositivos móveis não expande
- **Erro:** Menu permanece hidden após click
- **Impacto:** Navegação mobile comprometida
- **Solução Proposta:** Verificar media queries e estado do menu
- **Arquivos Relacionados:** `cinema-challenge-front/src/components/Header/`

---

### **Issue #006: Checkout - Erro ao processar pagamento**
- **Framework:** Cypress
- **Severidade:** 🟡 Média
- **Status:** 🔄 Aberta
- **Teste:** `checkout.cy.js - payment process`
- **Descrição:** Formulário de pagamento retorna erro genérico
- **Erro:** "Payment failed" sem mensagem específica
- **Impacto:** Usuários não completam reserva
- **Solução Proposta:** Melhorar mensagens de erro e validação de cartão
- **Arquivos Relacionados:** `cinema-challenge-front/src/pages/Checkout.jsx`

---

### **Issue #007: Profile - Foto de perfil não salva**
- **Framework:** Cypress
- **Severidade:** 🟡 Média
- **Status:** 🔄 Aberta
- **Teste:** `profile.cy.js - upload avatar`
- **Descrição:** Upload de foto de perfil falha silenciosamente
- **Erro:** Arquivo não é enviado ao servidor
- **Impacto:** Personalização de perfil limitada
- **Solução Proposta:** Implementar upload multipart/form-data
- **Arquivos Relacionados:** `cinema-challenge-back/src/controllers/userController.js`

---

### **Issue #008: Pesquisa - Resultados não filtram corretamente**
- **Framework:** Cypress
- **Severidade:** 🟡 Média
- **Status:** 🔄 Aberta
- **Teste:** `search.cy.js - filter results`
- **Descrição:** Busca retorna filmes que não correspondem ao termo
- **Erro:** Query de busca não filtra por título/gênero
- **Impacto:** UX de busca comprometida
- **Solução Proposta:** Corrigir regex de busca no backend
- **Arquivos Relacionados:** `cinema-challenge-back/src/controllers/movieController.js`

---

## 🟢 **Issues Baixas** (4)

### **Issue #009: UI - Tooltip não aparece em hover**
- **Framework:** Cypress
- **Severidade:** 🟢 Baixa
- **Status:** 🔄 Aberta
- **Teste:** `ui.cy.js - tooltips`
- **Descrição:** Tooltips informativos não exibem ao passar mouse
- **Erro:** Elemento com title mas sem tooltip visual
- **Impacto:** UX - falta de informações contextuais
- **Solução Proposta:** Implementar componente de Tooltip
- **Arquivos Relacionados:** `cinema-challenge-front/src/components/`

---

### **Issue #010: Acessibilidade - Labels faltando em inputs**
- **Framework:** Cypress (axe-core)
- **Severidade:** 🟢 Baixa
- **Status:** 🔄 Aberta
- **Teste:** `a11y.cy.js`
- **Descrição:** Alguns campos de formulário sem labels associados
- **Erro:** Violação WCAG 2.1 Level A
- **Impacto:** Acessibilidade para screen readers
- **Solução Proposta:** Adicionar <label> ou aria-label
- **Arquivos Relacionados:** Múltiplos formulários no frontend

---

## 📈 **Issues Adicionais (Descobertas em Code Review)**

### **Issue #011: Performance - Query lenta em listagem**
- **Framework:** Manual/Profiling
- **Severidade:** 🟡 Média
- **Status:** 🔄 Aberta
- **Descrição:** GET /api/v1/movies demora 3+ segundos com 100+ filmes
- **Impacto:** UX - carregamento lento
- **Solução Proposta:** Adicionar paginação e índices no MongoDB
- **Arquivos Relacionados:** `cinema-challenge-back/src/controllers/movieController.js`

---

### **Issue #012: Segurança - JWT sem expiração**
- **Framework:** Manual/Code Review
- **Severidade:** 🔴 Crítica
- **Status:** 🔄 Aberta
- **Descrição:** Tokens JWT gerados sem tempo de expiração
- **Impacto:** Segurança - tokens válidos indefinidamente
- **Solução Proposta:** Adicionar `expiresIn: '24h'` na geração do token
- **Arquivos Relacionados:** `cinema-challenge-back/src/controllers/authController.js`

---

## 📊 **Estatísticas por Framework**

### **Cypress** (8 issues)
- 🔴 Críticas: 4
- 🟡 Médias: 2
- 🟢 Baixas: 2

### **Postman** (2 issues)
- 🔴 Críticas: 2

### **Code Review/Manual** (2 issues)
- 🔴 Crítica: 1 (Segurança - JWT)
- 🟡 Média: 1 (Performance - Query)

### **Frameworks sem Issues**
- ✅ **Jest:** 61/61 testes passando
- ✅ **Robot Framework:** 5/5 testes passando
- ✅ **Playwright:** 3/3 testes passando

---

## 🎯 **Plano de Ação**

### **Sprint 1 - Semana 1-2** (Críticas)
- [ ] Issue #001 - Login timeout
- [ ] Issue #002 - Seletor de assentos
- [ ] Issue #003 - Imagens de filmes
- [ ] Issue #004 - Botão de exclusão
- [ ] Issue #018 - Postman login 401
- [ ] Issue #019 - ECONNREFUSED
- [ ] Issue #012 - JWT sem expiração

### **Sprint 2 - Semana 3-4** (Médias)
- [ ] Issue #005 - Menu mobile
- [ ] Issue #006 - Erro pagamento
- [ ] Issue #007 - Upload de foto
- [ ] Issue #008 - Pesquisa/filtros
- [ ] Issue #011 - Performance query

### **Sprint 3 - Semana 5-6** (Baixas + Manutenção)
- [ ] Issue #009 - Tooltips UI
- [ ] Issue #010 - Labels acessibilidade
- [ ] Refatoração geral
- [ ] Documentação técnica

---

## 📝 **Template para Novas Issues**

```markdown
### Issue #XXX: [Título curto e descritivo]
- **Framework:** [Cypress/Jest/Postman/Robot/Manual]
- **Severidade:** [🔴 Crítica / 🟡 Média / 🟢 Baixa]
- **Status:** [🔄 Aberta / 🔧 Em progresso / ✅ Resolvida]
- **Teste:** [Nome do teste que falhou]
- **Descrição:** [Descrição detalhada do problema]
- **Erro:** [Mensagem de erro ou stack trace]
- **Passos para Reproduzir:**
  1. [Passo 1]
  2. [Passo 2]
  3. [Passo 3]
- **Impacto:** [Impacto para usuários/sistema]
- **Solução Proposta:** [Como resolver]
- **Arquivos Relacionados:** [Lista de arquivos]
```

---

## 🔗 **Links Úteis**

- [Arquivo issues completo](../issues)
- [Testing Strategy](Testing-Strategy.md)
- [Cypress Tests](Cypress-Tests.md)
- [Postman Tests](Postman-Tests.md)
- [Troubleshooting](Troubleshooting.md)

---

**Última atualização:** 27/10/2025  
**Total de Issues:** 12  
**Issues Resolvidas:** 0  
**Taxa de Resolução:** 0% (meta: 80% em 6 semanas)  
**Frameworks sem Issues:** Jest (61/61), Robot (5/5), Playwright (3/3)
