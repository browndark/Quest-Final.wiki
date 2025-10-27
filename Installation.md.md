# 🚀 Instalação e Configuração

> Guia completo para configurar o ambiente de desenvolvimento do Cinema App

---

## 📋 **Pré-requisitos**

### **Software Necessário**

| Software | Versão Mínima | Versão Recomendada | Download |
|----------|---------------|-------------------|----------|
| Node.js | 16.x | 18.x ou superior | [nodejs.org](https://nodejs.org) |
| npm | 8.x | 9.x ou superior | Incluído com Node.js |
| MongoDB | 5.x | 6.x ou superior | [mongodb.com](https://www.mongodb.com/try/download/community) |
| Git | 2.x | Última versão | [git-scm.com](https://git-scm.com) |

### **Opcional (para testes)**
- Python 3.8+ (para Robot Framework)
- Java 11+ (para alguns testes)

---

## 📥 **Instalação Passo a Passo**

### **1. Clone o Repositório**

```bash
# Via HTTPS
git clone https://github.com/browndark/Quest-Final.git

# Ou via SSH
git clone git@github.com:browndark/Quest-Final.git

# Entre no diretório
cd Quest-Final
```

### **2. Instale Dependências do Backend**

```bash
cd cinema-challenge-back
npm install
```

**Pacotes principais instalados:**
- express
- mongoose
- jsonwebtoken
- bcryptjs
- cors
- dotenv
- swagger-ui-express

### **3. Instale Dependências do Frontend**

```bash
cd ../cinema-challenge-front
npm install
```

**Pacotes principais instalados:**
- react
- react-dom
- react-router-dom
- axios
- vite

### **4. Instale Dependências de Testes (Opcional)**

```bash
# Testes Jest (já inclusos no pacote principal)
cd ../Jest-test
npm install

# Testes Cypress
cd ../Cypress-test
npm install

# Testes Postman/Newman
cd ../postman-test
npm install -g newman

# Testes Robot Framework
pip install robotframework
pip install robotframework-requests
pip install robotframework-browser
rfbrowser init

# Testes Playwright
cd ../playwright-tests
npm install
npx playwright install
```

---

## ⚙️ **Configuração**

### **Backend - Arquivo `.env`**

Crie o arquivo `.env` em `cinema-challenge-back/`:

```bash
# Servidor
PORT=5000
NODE_ENV=development

# Banco de Dados
MONGODB_URI=mongodb://localhost:27017/cinema
# Ou para MongoDB Atlas:
# MONGODB_URI=mongodb+srv://usuario:senha@cluster.mongodb.net/cinema

# Autenticação
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRE=24h

# Configurações Opcionais
CORS_ORIGIN=http://localhost:3002
LOG_LEVEL=debug

# Modo de Teste (sem MongoDB)
USE_IN_MEMORY_DB=false
```

### **Frontend - Arquivo `.env`**

Crie o arquivo `.env` em `cinema-challenge-front/`:

```bash
# API Backend
VITE_API_URL=http://localhost:5000/api/v1

# Configurações do App
VITE_APP_NAME=Cinema App
VITE_APP_VERSION=3.0

# Porta do Servidor (opcional)
PORT=3002
```

---

## 🗄️ **Configuração do MongoDB**

### **Opção 1: MongoDB Local**

1. **Inicie o MongoDB:**
```bash
# Windows (como serviço)
net start MongoDB

# macOS/Linux
sudo systemctl start mongod
```

2. **Verifique se está rodando:**
```bash
mongosh
# Deve conectar ao MongoDB shell
```

### **Opção 2: MongoDB Atlas (Cloud)**

1. Acesse [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Crie uma conta gratuita
3. Crie um cluster
4. Configure Network Access (adicione seu IP)
5. Crie um usuário de banco de dados
6. Copie a string de conexão e adicione ao `.env`:

```bash
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/cinema?retryWrites=true&w=majority
```

### **Opção 3: Modo Smoke/Test (Sem Banco)**

Para testes sem MongoDB:

```bash
# No .env do backend
USE_IN_MEMORY_DB=true
```

Ou simplesmente não configure `MONGODB_URI`. O backend rodará em modo de teste.

---

## ▶️ **Iniciando a Aplicação**

### **Método 1: Terminais Separados (Recomendado)**

**Terminal 1 - Backend:**
```bash
cd cinema-challenge-back
npm start
```

**Terminal 2 - Frontend:**
```bash
cd cinema-challenge-front
npm run dev
```

### **Método 2: Script Único (PowerShell)**

```powershell
# Crie um arquivo start-all.ps1
Start-Process powershell -ArgumentList "-NoExit", "-Command", "cd cinema-challenge-back; npm start"
Start-Sleep -Seconds 2
Start-Process powershell -ArgumentList "-NoExit", "-Command", "cd cinema-challenge-front; npm run dev"
```

### **Método 3: Usando Concurrently**

```bash
# Instale concurrently no diretório raiz
npm install -g concurrently

# Adicione ao package.json raiz:
{
  "scripts": {
    "dev": "concurrently \"npm start --prefix cinema-challenge-back\" \"npm run dev --prefix cinema-challenge-front\""
  }
}

# Execute:
npm run dev
```

---

## ✅ **Verificação da Instalação**

### **1. Verifique o Backend**

```bash
# Health check
curl http://localhost:5000/api/v1/health

# Ou abra no navegador:
# http://localhost:5000/api/v1/health
```

**Resposta esperada:**
```json
{
  "status": "healthy",
  "timestamp": "2025-10-27T...",
  "uptime": 123.45
}
```

### **2. Verifique a API Docs**

Acesse: http://localhost:5000/api/v1/docs

Você deve ver a interface do Swagger com toda a documentação da API.

### **3. Verifique o Frontend**

Acesse: http://localhost:3002

Você deve ver a página inicial do Cinema App.

### **4. Execute um Teste Rápido**

```bash
# Teste Jest
cd Jest-test
npm test

# Deve mostrar: 61 tests passed
```

---

## 🐛 **Troubleshooting Comum**

### **Erro: "Cannot find module"**

**Solução:**
```bash
# Reinstale as dependências
rm -rf node_modules package-lock.json
npm install
```

### **Erro: "MongoDB connection failed"**

**Soluções:**
1. Verifique se o MongoDB está rodando
2. Verifique a string de conexão no `.env`
3. Use modo smoke: `USE_IN_MEMORY_DB=true`

### **Erro: "Port already in use"**

**Solução:**
```bash
# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Linux/macOS
lsof -i :5000
kill -9 <PID>

# Ou mude a porta no .env
PORT=5001
```

### **Erro: "CORS policy"**

**Solução:**
```bash
# No backend .env, configure:
CORS_ORIGIN=http://localhost:3002
```

---

## 🔄 **Atualizando o Projeto**

```bash
# Obtenha as últimas mudanças
git pull origin atualizacao3.0

# Atualize dependências do backend
cd cinema-challenge-back
npm install

# Atualize dependências do frontend
cd ../cinema-challenge-front
npm install

# Execute migrações (se necessário)
npm run migrate
```

---

## 📦 **Instalação via Docker (Alternativa)**

```bash
# Build das imagens
docker-compose build

# Inicie os containers
docker-compose up

# Em modo detached
docker-compose up -d
```

Ver [Docker Setup](Docker-Setup.md) para mais detalhes.

---

## 🎓 **Próximos Passos**

Após a instalação:

1. 📖 Leia o [Guia de Uso](User-Guide.md)
2. 🏗️ Entenda a [Arquitetura](Architecture.md)
3. 🧪 Execute os [Testes](Testing-Strategy.md)
4. 🤝 Veja como [Contribuir](Contributing.md)

---

## 💡 **Dicas**

- Use **VS Code** com as extensões:
  - ESLint
  - Prettier
  - REST Client
  - Thunder Client (alternativa ao Postman)
  
- Configure **nodemon** para auto-reload:
```bash
npm install -g nodemon
nodemon src/index.js
```

- Use **React DevTools** no navegador para debug

---

**Problemas?** [Abra uma issue](https://github.com/browndark/Quest-Final/issues) ou consulte o [FAQ](FAQ.md)
