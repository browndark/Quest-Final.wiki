# ❓ FAQ - Perguntas Frequentes

> Respostas rápidas para dúvidas comuns sobre o Cinema App

---

## 🚀 **Instalação e Configuração**

### **Q: Quais são os pré-requisitos para rodar o projeto?**

**A:** Você precisa de:
- Node.js 16+ (recomendado 18+)
- npm 8+
- MongoDB 5+ (ou MongoDB Atlas)
- Git

Para testes adicionais:
- Python 3.8+ (Robot Framework)
- Java 11+ (alguns testes)

Ver [Installation Guide](Installation.md) para detalhes.

---

### **Q: Como faço para rodar o projeto sem MongoDB instalado?**

**A:** Configure o backend em **modo smoke/test**:

```bash
# No arquivo cinema-challenge-back/.env
USE_IN_MEMORY_DB=true

# Ou simplesmente não configure MONGODB_URI
# O backend detectará automaticamente e rodará sem banco
```

---

### **Q: Qual porta o backend usa?**

**A:** Por padrão, o backend usa a porta **5000**, mas pode ser configurado:

```bash
# cinema-challenge-back/.env
PORT=5000  # ou qualquer porta disponível
```

Para testes Robot Framework, a porta está configurada como **3000**.

---

### **Q: Como resolvo o erro "Port already in use"?**

**A:**

**Windows:**
```powershell
# Encontrar processo usando a porta
netstat -ano | findstr :5000

# Matar o processo
taskkill /PID <PID> /F
```

**Linux/macOS:**
```bash
# Encontrar processo
lsof -i :5000

# Matar processo
kill -9 <PID>
```

Ou simplesmente mude a porta no `.env`.

---

### **Q: O frontend não conecta ao backend. O que fazer?**

**A:** Verifique:

1. **Backend está rodando?**
   ```bash
   curl http://localhost:5000/api/v1/health
   ```

2. **Porta correta no frontend?**
   ```bash
   # cinema-challenge-front/.env
   VITE_API_URL=http://localhost:5000/api/v1
   ```

3. **CORS configurado?**
   ```bash
   # cinema-challenge-back/.env
   CORS_ORIGIN=http://localhost:3002
   ```

Ver [Troubleshooting](Troubleshooting.md) para mais soluções.

---

## 🧪 **Testes**

### **Q: Quantos testes existem no projeto?**

**A:** O projeto tem **110 testes** distribuídos em:
- Jest: 61 testes (100% passando)
- Cypress: 23 testes (70% passando)
- Postman: 18 testes (28% passando)
- Robot Framework: 5 testes (100% passando)
- Playwright: 3 testes (100% passando)

Ver [Testing Strategy](Testing-Strategy.md) para detalhes.

---

### **Q: Como executar todos os testes de uma vez?**

**A:** No PowerShell:

```powershell
# Script simples
cd Jest-test; npm test; cd ..
cd Cypress-test; npm run cypress:run; cd ..
cd postman-test; .\scripts\run-postman.ps1; cd ..
cd robot-tests; robot -d reports .; cd ..
```

Ou crie um script `run-all-tests.ps1`:
```powershell
Write-Host "Running Jest..." -ForegroundColor Green
cd Jest-test; npm test; cd ..

Write-Host "Running Cypress..." -ForegroundColor Green
cd Cypress-test; npm run cypress:run; cd ..

Write-Host "Running Postman..." -ForegroundColor Green
cd postman-test; .\scripts\run-postman.ps1; cd ..

Write-Host "Running Robot..." -ForegroundColor Green
cd robot-tests; robot -d reports .; cd ..
```

---

### **Q: Por que alguns testes Cypress estão falhando?**

**A:** Há **7 testes falhando** catalogados como issues críticas e médias:
- Login timeout (#001)
- Seletor de assentos (#002)
- Imagens de filmes (#003)
- Botão admin (#004)
- Menu mobile (#005)
- Erro pagamento (#006)
- Upload de foto (#007)

Ver [Issues](Issues.md) para detalhes e plano de correção.

---

### **Q: Como ver o relatório de cobertura do Jest?**

**A:**

```bash
cd Jest-test

# Executar testes com cobertura
npm run test:coverage

# Abrir relatório HTML (Windows)
start coverage/lcov-report/index.html

# macOS
open coverage/lcov-report/index.html

# Linux
xdg-open coverage/lcov-report/index.html
```

Cobertura atual: **94.16%** 🎉

---

### **Q: Os testes Postman estão falhando. Por quê?**

**A:** As principais causas são:
- **Issue #018:** Login retorna 401 (credenciais ou banco)
- **Issue #019:** ECONNREFUSED (backend não rodando)

**Soluções:**
1. Garantir backend rodando: `cd cinema-challenge-back && npm start`
2. Verificar porta no environment do Postman
3. Criar usuário admin no banco:
   ```bash
   mongosh
   use cinema
   db.users.insertOne({
     email: "admin@cinema.com",
     password: "$2a$10$hashaqui",
     role: "admin"
   })
   ```

---

## 🔧 **Desenvolvimento**

### **Q: Como adicionar um novo filme ao banco de dados?**

**A:**

**Via API (Postman/Thunder Client):**
```
POST http://localhost:5000/api/v1/movies
Headers: {
  "Authorization": "Bearer <admin-token>",
  "Content-Type": "application/json"
}
Body: {
  "title": "Novo Filme",
  "description": "Descrição",
  "duration": 120,
  "genre": "Ação",
  "rating": "PG-13",
  "posterUrl": "https://..."
}
```

**Via MongoDB:**
```bash
mongosh
use cinema
db.movies.insertOne({
  title: "Novo Filme",
  description: "Descrição aqui",
  duration: 120,
  genre: "Ação",
  rating: "PG-13",
  posterUrl: "https://image.url/poster.jpg",
  releaseDate: new Date()
})
```

---

### **Q: Como criar um usuário admin?**

**A:**

**Opção 1 - Via Script (Recomendado):**
```bash
cd cinema-challenge-back
npm run seed:admin
```

**Opção 2 - Via MongoDB:**
```bash
mongosh
use cinema
db.users.insertOne({
  email: "admin@cinema.com",
  password: "$2a$10$X5Y.../...", // hash bcrypt de "admin123"
  name: "Admin",
  role: "admin",
  createdAt: new Date()
})
```

**Opção 3 - Via API (se registro aberto):**
```
POST /api/v1/auth/register
{
  "email": "admin@cinema.com",
  "password": "admin123",
  "name": "Admin"
}
```
Depois altere o role manualmente no banco para "admin".

---

### **Q: Como adiciono um novo endpoint à API?**

**A:** Siga o padrão MVC:

1. **Criar o controller** (`controllers/meuController.js`):
```javascript
exports.meuMetodo = async (req, res) => {
  try {
    // lógica aqui
    res.json({ success: true });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
};
```

2. **Criar a rota** (`routes/minhaRota.js`):
```javascript
const express = require('express');
const router = express.Router();
const { meuMetodo } = require('../controllers/meuController');

router.get('/endpoint', meuMetodo);

module.exports = router;
```

3. **Registrar no `routes/index.js`**:
```javascript
const minhaRota = require('./minhaRota');
app.use('/api/v1/minhaRota', minhaRota);
```

---

### **Q: Como ativo o modo debug?**

**A:**

**Backend:**
```bash
# .env
NODE_ENV=development
LOG_LEVEL=debug
```

**Frontend (React DevTools):**
- Instale extensão React Developer Tools
- Abra DevTools (F12)
- Vá para aba "⚛️ Components"

**VS Code:**
Crie `.vscode/launch.json`:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Backend",
      "program": "${workspaceFolder}/cinema-challenge-back/src/index.js",
      "envFile": "${workspaceFolder}/cinema-challenge-back/.env"
    }
  ]
}
```

---

## 📚 **Arquitetura**

### **Q: Qual a arquitetura do projeto?**

**A:** O projeto segue arquitetura **Cliente-Servidor (Client-Server)**:
- **Frontend:** React SPA (Single Page Application)
- **Backend:** API REST em Node.js/Express (padrão MVC)
- **Banco:** MongoDB (NoSQL)

Ver [Architecture](Architecture.md) para diagrama completo.

---

### **Q: Por que usar MongoDB ao invés de SQL?**

**A:** Vantagens do MongoDB para este projeto:
- ✅ Esquema flexível (fácil adicionar campos)
- ✅ JSON nativo (integração perfeita com Node.js/React)
- ✅ Performance em leitura (catálogo de filmes)
- ✅ Escalabilidade horizontal (sharding)
- ✅ Fácil setup com MongoDB Atlas (cloud gratuito)

Para um cinema pequeno-médio, MongoDB é ideal.

---

### **Q: O projeto usa Redux?**

**A:** Não, o projeto usa **Context API** do React para gerenciamento de estado.

**Por quê?**
- ✅ Mais simples e nativo do React
- ✅ Suficiente para escopo atual
- ✅ Menos boilerplate
- ✅ Mais fácil de aprender

Se o app crescer muito, pode migrar para Redux/Zustand futuramente.

---

## 🔐 **Segurança**

### **Q: Como funciona a autenticação?**

**A:** O projeto usa **JWT (JSON Web Tokens)**:

1. Usuário faz login com email/senha
2. Backend valida credenciais (bcrypt)
3. Backend gera token JWT (válido por 24h)
4. Frontend armazena token (Context API + localStorage)
5. Requisições subsequentes incluem token no header
6. Backend valida token em rotas protegidas

Ver [Architecture - Autenticação](Architecture.md#autenticação) para fluxo completo.

---

### **Q: As senhas são armazenadas com segurança?**

**A:** Sim! As senhas são **hasheadas com bcrypt** (10 rounds de salt).

Exemplo:
```javascript
// Ao criar usuário
const hashedPassword = await bcrypt.hash(password, 10);

// Ao validar login
const isValid = await bcrypt.compare(password, user.password);
```

**NUNCA** armazenamos senhas em texto plano.

---

### **Q: Como adiciono autenticação em uma nova rota?**

**A:**

```javascript
// routes/minhaRota.js
const { authenticate } = require('../middleware/auth');

// Rota protegida (precisa estar logado)
router.get('/protegida', authenticate, meuController.metodo);

// Rota admin (precisa ser admin)
router.delete('/admin-only', authenticate, authorize('admin'), meuController.delete);
```

---

## 🐛 **Troubleshooting**

### **Q: Erro "Cannot find module"**

**A:**

```bash
# Deletar node_modules e reinstalar
rm -rf node_modules package-lock.json
npm install
```

---

### **Q: Erro "MongoDB connection failed"**

**A:**

1. **MongoDB está rodando?**
   ```bash
   # Windows
   net start MongoDB
   
   # Linux/macOS
   sudo systemctl status mongod
   ```

2. **String de conexão correta?**
   ```bash
   # .env
   MONGODB_URI=mongodb://localhost:27017/cinema
   ```

3. **Use modo teste:**
   ```bash
   USE_IN_MEMORY_DB=true
   ```

---

### **Q: CORS error no frontend**

**A:**

**Backend** (`cinema-challenge-back/.env`):
```bash
CORS_ORIGIN=http://localhost:3002
```

**Ou no `src/index.js`:**
```javascript
app.use(cors({
  origin: 'http://localhost:3002',
  credentials: true
}));
```

---

### **Q: Testes Robot Framework demorando muito**

**A:** Isso é normal. Testes Robot são mais lentos porque:
- Inicializam browser real
- Fazem requisições HTTP reais
- Aguardam elementos na página

**Dicas:**
- Use `headless: true` para testes mais rápidos
- Execute apenas testes essenciais
- Use tags: `robot -i smoke` (apenas smoke tests)

---

## 📊 **Git e Versionamento**

### **Q: Qual branch devo usar?**

**A:** 
- **main:** Produção (estável)
- **develop:** Desenvolvimento (features integradas)
- **atualizacao3.0:** Branch atual de melhorias (outubro 2025)

Crie feature branches a partir de `develop`:
```bash
git checkout develop
git pull
git checkout -b feature/minha-feature
```

---

### **Q: Como faço um commit seguindo boas práticas?**

**A:** Use **Conventional Commits**:

```bash
# Features
git commit -m "feat: add movie search functionality"

# Fixes
git commit -m "fix: resolve login timeout issue #001"

# Docs
git commit -m "docs: update installation guide"

# Tests
git commit -m "test: add unit tests for auth controller"

# Refactor
git commit -m "refactor: improve error handling"
```

Padrão: `tipo(escopo): descrição`

Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

---

## 💡 **Outras Perguntas**

### **Q: Posso usar este projeto comercialmente?**

**A:** Este projeto é parte de um **Quest Final - Programa de Formação em QA**.
Verifique a licença antes de uso comercial.

---

### **Q: Como contribuo para o projeto?**

**A:** Ver [Contributing Guide](Contributing.md) para processo completo.

Resumo:
1. Fork o repositório
2. Crie uma branch (`git checkout -b feature/minha-feature`)
3. Commit suas mudanças (`git commit -m 'feat: add feature'`)
4. Push para a branch (`git push origin feature/minha-feature`)
5. Abra um Pull Request

---

### **Q: Onde reporto bugs?**

**A:** 

1. **Verifique se já existe:** [Issues Catalog](Issues.md)
2. **Crie nova issue:** [GitHub Issues](https://github.com/browndark/Quest-Final/issues)
3. **Use o template:** Ver [Issues.md](Issues.md#template-para-novas-issues)

---

### **Q: Posso usar este projeto como portfólio?**

**A:** Sim! Este projeto demonstra:
- ✅ Fullstack development (React + Node.js + MongoDB)
- ✅ Testing automation (Jest, Cypress, Postman, Robot)
- ✅ API REST
- ✅ Authentication (JWT)
- ✅ Git workflow
- ✅ Documentation

Excelente para portfólio de QA ou Fullstack Developer.

---

## 📞 **Precisa de Mais Ajuda?**

- 📖 [Leia a Documentação Completa](Home.md)
- 🐛 [Veja Issues Conhecidas](Issues.md)
- 🔧 [Guia de Troubleshooting](Troubleshooting.md)
- 💬 [Discussões no GitHub](https://github.com/browndark/Quest-Final/discussions)
- 📧 [Entre em contato](mailto:brunodecastro2909@gmail.com)

---

**Não encontrou sua pergunta?**  
[Abra uma issue](https://github.com/browndark/Quest-Final/issues/new) ou [inicie uma discussão](https://github.com/browndark/Quest-Final/discussions/new)!

---

**Última atualização:** 27/10/2025  
**Perguntas:** 35+  
**Categorias:** 7
