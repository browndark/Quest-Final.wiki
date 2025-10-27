# 🔧 Troubleshooting

> Guia de resolução de problemas comuns do Cinema App

---

## 🚨 **Problemas Mais Comuns**

### **Índice Rápido**

1. [Instalação e Dependências](#instalação-e-dependências)
2. [Backend - API](#backend---api)
3. [Frontend - React](#frontend---react)
4. [Banco de Dados - MongoDB](#banco-de-dados---mongodb)
5. [Testes](#testes)
6. [Git e Versionamento](#git-e-versionamento)
7. [Performance](#performance)

---

## 📦 **Instalação e Dependências**

### **Problema: `npm install` falha com erro de permissão**

**Sintomas:**
```
Error: EACCES: permission denied
```

**Solução (Windows):**
```powershell
# Executar PowerShell como Administrador
npm install
```

**Solução (Linux/macOS):**
```bash
# Não use sudo! Configure npm corretamente
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.profile
source ~/.profile
npm install
```

---

### **Problema: "Cannot find module"**

**Sintomas:**
```
Error: Cannot find module 'express'
Error: Cannot find module '@/components/Header'
```

**Solução:**

```bash
# Backend
cd cinema-challenge-back
rm -rf node_modules package-lock.json
npm install

# Frontend
cd cinema-challenge-front
rm -rf node_modules package-lock.json
npm install

# Root (testes)
cd Jest-test
npm install
```

---

### **Problema: Versão do Node.js incompatível**

**Sintomas:**
```
Error: The engine "node" is incompatible with this module
```

**Solução:**

```bash
# Verificar versão atual
node --version

# Precisa ser 16+ (recomendado 18+)

# Instalar via nvm (recomendado)
# Windows: https://github.com/coreybutler/nvm-windows
# Linux/macOS: https://github.com/nvm-sh/nvm

nvm install 18
nvm use 18
```

---

## 🔌 **Backend - API**

### **Problema: "Port 5000 already in use"**

**Sintomas:**
```
Error: listen EADDRINUSE: address already in use :::5000
```

**Solução 1 - Matar processo:**

**Windows:**
```powershell
# Encontrar PID do processo
netstat -ano | findstr :5000

# Matar processo (substitua <PID>)
taskkill /PID <PID> /F
```

**Linux/macOS:**
```bash
# Encontrar PID
lsof -i :5000

# Matar processo
kill -9 <PID>
```

**Solução 2 - Mudar porta:**

```bash
# cinema-challenge-back/.env
PORT=5001  # ou qualquer porta disponível
```

Lembre-se de atualizar o frontend também:
```bash
# cinema-challenge-front/.env
VITE_API_URL=http://localhost:5001/api/v1
```

---

### **Problema: Backend não responde/trava**

**Sintomas:**
- Requisições ficam "pending"
- Timeout após 30+ segundos
- Terminal sem logs

**Diagnóstico:**

```bash
# Verificar se está rodando
curl http://localhost:5000/api/v1/health

# Verificar logs do terminal onde rodou npm start
```

**Soluções:**

1. **Reiniciar servidor:**
   ```bash
   # Ctrl+C para parar
   npm start
   ```

2. **Verificar conexão MongoDB:**
   ```bash
   # No código, adicione logs
   mongoose.connection.on('connected', () => {
     console.log('MongoDB conectado!');
   });
   ```

3. **Usar modo smoke (sem banco):**
   ```bash
   # .env
   USE_IN_MEMORY_DB=true
   ```

---

### **Problema: JWT "invalid signature"**

**Sintomas:**
```json
{
  "error": "JsonWebTokenError: invalid signature"
}
```

**Causas:**
- Token gerado com um `JWT_SECRET` diferente
- Token corrompido
- Token expirado

**Solução:**

```bash
# 1. Garantir JWT_SECRET consistente
# cinema-challenge-back/.env
JWT_SECRET=seu-secret-deve-ser-igual-sempre

# 2. Fazer login novamente para gerar novo token

# 3. Verificar se token está sendo enviado corretamente
# Headers: { Authorization: 'Bearer <token>' }
```

---

### **Problema: CORS error**

**Sintomas:**
```
Access to fetch at 'http://localhost:5000/api/v1/movies' from origin
'http://localhost:3002' has been blocked by CORS policy
```

**Solução:**

```javascript
// cinema-challenge-back/src/index.js
const cors = require('cors');

app.use(cors({
  origin: 'http://localhost:3002', // ou process.env.CORS_ORIGIN
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));
```

```bash
# .env
CORS_ORIGIN=http://localhost:3002
```

---

## ⚛️ **Frontend - React**

### **Problema: "Vite server not starting"**

**Sintomas:**
```
Error: Could not automatically determine entry point
```

**Solução:**

```bash
# Verificar se index.html existe na raiz
ls index.html

# Verificar vite.config.js
cat vite.config.js

# Reinstalar
rm -rf node_modules
npm install
npm run dev
```

---

### **Problema: Página em branco (White Screen)**

**Sintomas:**
- Frontend carrega mas mostra página branca
- Console pode ter erros

**Diagnóstico:**

```bash
# Abrir DevTools (F12)
# Verificar aba Console para erros
# Verificar aba Network para requisições falhando
```

**Soluções comuns:**

1. **Erro de importação:**
   ```javascript
   // Errado
   import Header from '@/components/header'  // case-sensitive!
   
   // Correto
   import Header from '@/components/Header'
   ```

2. **API não respondendo:**
   ```bash
   # Garantir backend está rodando
   curl http://localhost:5000/api/v1/health
   ```

3. **Erro no router:**
   ```javascript
   // Verificar se BrowserRouter está envolvendo App
   import { BrowserRouter } from 'react-router-dom';
   
   <BrowserRouter>
     <App />
   </BrowserRouter>
   ```

---

### **Problema: "Failed to fetch" ao chamar API**

**Sintomas:**
```
TypeError: Failed to fetch
```

**Diagnóstico:**

```javascript
// Adicionar logs no axios client
// cinema-challenge-front/src/api/client.js
axios.interceptors.request.use(config => {
  console.log('Requesting:', config.url);
  return config;
});

axios.interceptors.response.use(
  response => {
    console.log('Success:', response.status);
    return response;
  },
  error => {
    console.error('Error:', error.response || error);
    return Promise.reject(error);
  }
);
```

**Soluções:**

1. **Backend não está rodando:**
   ```bash
   cd cinema-challenge-back
   npm start
   ```

2. **URL incorreta:**
   ```bash
   # .env
   VITE_API_URL=http://localhost:5000/api/v1  # sem / no final!
   ```

3. **CORS:** Ver seção CORS acima

---

## 🗄️ **Banco de Dados - MongoDB**

### **Problema: "MongoNetworkError: connect ECONNREFUSED"**

**Sintomas:**
```
MongoNetworkError: connect ECONNREFUSED 127.0.0.1:27017
```

**Solução:**

**Windows:**
```powershell
# Verificar se serviço está rodando
net start | findstr MongoDB

# Se não estiver, iniciar
net start MongoDB

# Ou instalar como serviço
mongod --install
```

**Linux:**
```bash
# Verificar status
sudo systemctl status mongod

# Iniciar
sudo systemctl start mongod

# Habilitar auto-start
sudo systemctl enable mongod
```

**macOS:**
```bash
# Com Homebrew
brew services start mongodb-community
```

---

### **Problema: "Authentication failed"**

**Sintomas:**
```
MongoError: Authentication failed
```

**Solução:**

```bash
# Opção 1: Usar sem autenticação (desenvolvimento)
MONGODB_URI=mongodb://localhost:27017/cinema

# Opção 2: Criar usuário no MongoDB
mongosh
use admin
db.createUser({
  user: "cinemaUser",
  pwd: "cinemaPass",
  roles: ["readWrite", "dbAdmin"]
})

# Depois usar:
MONGODB_URI=mongodb://cinemaUser:cinemaPass@localhost:27017/cinema
```

---

### **Problema: Dados não aparecem após seeding**

**Sintomas:**
- Script de seed executa sem erro
- Mas dados não aparecem no banco

**Diagnóstico:**

```bash
mongosh
use cinema
db.movies.countDocuments()  # Deve retornar > 0
db.movies.find().pretty()   # Ver documentos
```

**Solução:**

```javascript
// Verificar se script de seed está aguardando conexão
const mongoose = require('mongoose');

async function seed() {
  await mongoose.connect(process.env.MONGODB_URI);
  
  await Movie.deleteMany({}); // Limpar antes
  
  await Movie.insertMany([...]);
  
  await mongoose.connection.close(); // Importante!
}

seed();
```

---

## 🧪 **Testes**

### **Problema: Jest - "Test suite failed to run"**

**Sintomas:**
```
FAIL  tests/sum.test.js
Test suite failed to run
SyntaxError: Cannot use import statement outside a module
```

**Solução:**

```json
// package.json
{
  "type": "module", // Adicionar se usando ES modules
  "jest": {
    "transform": {
      "^.+\\.js$": "babel-jest"
    }
  }
}
```

Ou usar CommonJS:
```javascript
// Trocar
import sum from './sum';

// Por
const sum = require('./sum');
```

---

### **Problema: Cypress - "Timed out retrying"**

**Sintomas:**
```
CypressError: Timed out retrying: Expected to find element: '.button',
but never found it.
```

**Soluções:**

1. **Aumentar timeout:**
   ```javascript
   cy.get('.button', { timeout: 10000 }).click();
   ```

2. **Aguardar requisição:**
   ```javascript
   cy.intercept('GET', '/api/v1/movies').as('getMovies');
   cy.visit('/movies');
   cy.wait('@getMovies');
   cy.get('.movie-card').should('exist');
   ```

3. **Verificar seletor:**
   ```javascript
   // Usar Cypress Test Runner para inspecionar elemento
   cy.get('[data-testid="submit-button"]').click();
   ```

---

### **Problema: Postman - "ECONNREFUSED"**

**Sintomas:**
```
Error: connect ECONNREFUSED 127.0.0.1:5000
```

**Checklist:**

- [ ] Backend está rodando? `curl http://localhost:5000/api/v1/health`
- [ ] Porta correta no Postman environment?
- [ ] Firewall bloqueando conexão?
- [ ] Antivírus interferindo?

**Solução:**

```bash
# 1. Garantir backend rodando
cd cinema-challenge-back
npm start

# 2. Testar manualmente
curl http://localhost:5000/api/v1/health

# 3. Atualizar environment no Postman
{
  "baseUrl": "http://localhost:5000/api/v1"
}
```

---

### **Problema: Robot Framework - "Browser library not initialized"**

**Sintomas:**
```
ImportError: Browser library not initialized
```

**Solução:**

```bash
# Instalar browser library
pip install robotframework-browser

# Inicializar browsers
rfbrowser init

# Ou com Playwright
npx playwright install
```

---

## 🔀 **Git e Versionamento**

### **Problema: "fatal: not a git repository"**

**Sintomas:**
```
fatal: not a git repository (or any of the parent directories): .git
```

**Solução:**

```bash
# Verificar se está no diretório correto
pwd  # Linux/macOS
cd   # Windows

# Se não for repositório git, inicializar
git init

# Ou clonar novamente
cd ..
git clone https://github.com/browndark/Quest-Final.git
```

---

### **Problema: "Your branch is behind"**

**Sintomas:**
```
Your branch is behind 'origin/atualizacao3.0' by 5 commits
```

**Solução:**

```bash
# Puxar mudanças
git pull origin atualizacao3.0

# Se houver conflitos
git status  # Ver arquivos em conflito
# Editar arquivos, resolver conflitos
git add .
git commit -m "merge: resolve conflicts"
```

---

### **Problema: Arquivos grandes não fazem commit**

**Sintomas:**
```
error: GH001: Large files detected
```

**Solução:**

```bash
# Adicionar ao .gitignore
echo "node_modules/" >> .gitignore
echo "coverage/" >> .gitignore
echo "*.log" >> .gitignore

# Remover do staging
git reset HEAD <arquivo-grande>

# Ou usar Git LFS para arquivos grandes legítimos
git lfs install
git lfs track "*.mp4"
git add .gitattributes
git commit -m "chore: configure git lfs"
```

---

## ⚡ **Performance**

### **Problema: Frontend muito lento**

**Diagnóstico:**

```bash
# Abrir DevTools
# Aba Performance
# Gravar enquanto interage
# Analisar flamegraph
```

**Soluções:**

1. **Lazy loading de componentes:**
   ```javascript
   import React, { lazy, Suspense } from 'react';
   
   const MovieDetail = lazy(() => import('./pages/MovieDetail'));
   
   <Suspense fallback={<div>Carregando...</div>}>
     <MovieDetail />
   </Suspense>
   ```

2. **Memoização:**
   ```javascript
   import { memo, useMemo, useCallback } from 'react';
   
   const MovieCard = memo(({ movie }) => {
     // ...
   });
   
   const expensiveCalc = useMemo(() => {
     return heavyComputation(data);
   }, [data]);
   ```

3. **Paginação:**
   ```javascript
   // Ao invés de carregar todos os filmes
   GET /api/v1/movies?page=1&limit=10
   ```

---

### **Problema: API lenta**

**Diagnóstico:**

```javascript
// Adicionar logs de tempo
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`${req.method} ${req.path} - ${duration}ms`);
  });
  next();
});
```

**Soluções:**

1. **Índices no MongoDB:**
   ```javascript
   // models/Movie.js
   movieSchema.index({ title: 'text' });
   movieSchema.index({ genre: 1 });
   ```

2. **Paginação:**
   ```javascript
   const page = parseInt(req.query.page) || 1;
   const limit = parseInt(req.query.limit) || 10;
   const skip = (page - 1) * limit;
   
   const movies = await Movie.find()
     .limit(limit)
     .skip(skip);
   ```

3. **Cache:**
   ```javascript
   // Instalar redis
   npm install redis
   
   // Cachear resultados
   const cacheKey = `movies:${page}:${limit}`;
   const cached = await redis.get(cacheKey);
   if (cached) return res.json(JSON.parse(cached));
   
   const movies = await Movie.find().limit(limit);
   await redis.setex(cacheKey, 3600, JSON.stringify(movies));
   ```

---

## 🆘 **Quando Tudo Mais Falhar**

### **Reset Completo**

```bash
# 1. Backup (se necessário)
git stash
cp -r . ../backup-cinema-app

# 2. Limpar tudo
rm -rf node_modules package-lock.json
cd cinema-challenge-back
rm -rf node_modules package-lock.json
cd ../cinema-challenge-front
rm -rf node_modules package-lock.json

# 3. Reinstalar
cd ../cinema-challenge-back
npm install
cd ../cinema-challenge-front
npm install

# 4. Limpar MongoDB
mongosh
use cinema
db.dropDatabase()

# 5. Restartar tudo
cd cinema-challenge-back
npm start
# Novo terminal
cd cinema-challenge-front
npm run dev
```

---

## 📞 **Precisa de Mais Ajuda?**

1. **Verifique documentação:**
   - [FAQ](FAQ.md)
   - [Issues Catalogadas](Issues.md)
   - [Installation Guide](Installation.md)

2. **Logs detalhados:**
   ```bash
   # Backend
   NODE_ENV=development LOG_LEVEL=debug npm start
   
   # Frontend (Vite)
   npm run dev -- --debug
   ```

3. **Busque no GitHub Issues:**
   - https://github.com/browndark/Quest-Final/issues

4. **Crie uma issue:**
   - Use template de [Bug Report](Issues.md#template-para-novas-issues)

---
  
**Total de Soluções:** 30+  
**Categorias:** 7
