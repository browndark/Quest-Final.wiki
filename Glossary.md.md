# 📖 Glossário

> Termos técnicos e conceitos usados no Cinema App

---

## 🔤 **Índice Alfabético**

[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) | [H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) | [O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) | [V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z)

---

## A

### **API (Application Programming Interface)**
Interface que permite comunicação entre diferentes sistemas. No Cinema App, a API REST expõe endpoints para o frontend consumir dados.

**Exemplo:** `GET /api/v1/movies` retorna lista de filmes

### **Authentication (Autenticação)**
Processo de verificar a identidade de um usuário. No projeto, usa JWT para autenticação.

**Exemplo:** Login com email/senha retorna token JWT

### **Authorization (Autorização)**
Processo de verificar se um usuário tem permissão para acessar um recurso.

**Exemplo:** Apenas admins podem deletar filmes

### **Axios**
Biblioteca JavaScript para fazer requisições HTTP. Usada no frontend para se comunicar com a API.

```javascript
const response = await axios.get('/api/v1/movies');
```

---

## B

### **Backend**
Parte do sistema que roda no servidor, gerencia lógica de negócios, banco de dados e APIs.

**Tecnologias:** Node.js, Express, MongoDB

### **bcrypt**
Biblioteca para hashing de senhas. Garante que senhas sejam armazenadas de forma segura.

```javascript
const hash = await bcrypt.hash(password, 10);
```

### **Browser Library**
Biblioteca do Robot Framework para automação de testes em browsers usando Playwright.

```robot
Library    Browser
```

---

## C

### **CI/CD (Continuous Integration/Continuous Deployment)**
Prática de automatizar integração e deploy de código.

**Ferramentas:** GitHub Actions, Jenkins, GitLab CI

### **CORS (Cross-Origin Resource Sharing)**
Mecanismo que permite ou restringe requisições de diferentes origens.

```javascript
app.use(cors({ origin: 'http://localhost:3002' }));
```

### **Context API**
Recurso nativo do React para gerenciamento de estado global sem Redux.

```javascript
const AuthContext = React.createContext();
```

### **Controller**
Camada do MVC que contém a lógica de negócios e manipula requisições.

**Exemplo:** `authController.js`, `movieController.js`

### **Coverage (Cobertura de Código)**
Métrica que indica percentual do código testado.

**Projeto atual:** 94.16% (Jest)

### **Cypress**
Framework de testes E2E para aplicações web.

```javascript
cy.visit('/login');
cy.get('[name="email"]').type('user@test.com');
```

---

## D

### **Database (Banco de Dados)**
Sistema para armazenar e gerenciar dados. Projeto usa MongoDB.

### **Dependency Injection**
Padrão de design onde dependências são fornecidas externamente.

### **DevTools**
Ferramentas de desenvolvedor do navegador (F12) para debug.

### **Docker**
Plataforma para containerização de aplicações.

```yaml
# docker-compose.yml
services:
  backend:
    build: ./cinema-challenge-back
```

### **DOM (Document Object Model)**
Representação em árvore de documentos HTML/XML.

---

## E

### **E2E (End-to-End) Tests**
Testes que simulam fluxo completo do usuário.

**Frameworks:** Cypress, Playwright, Robot Framework

### **Endpoint**
URL específica de uma API que realiza uma ação.

**Exemplos:**
- `POST /api/v1/auth/login`
- `GET /api/v1/movies/:id`

### **Environment Variables (Variáveis de Ambiente)**
Configurações externas ao código, armazenadas em arquivos `.env`.

```bash
PORT=5000
MONGODB_URI=mongodb://localhost:27017/cinema
```

### **Express**
Framework web minimalista para Node.js.

```javascript
const express = require('express');
const app = express();
```

---

## F

### **Fixtures**
Dados de teste pré-definidos usados em testes automatizados.

```javascript
// cypress/fixtures/user.json
{
  "email": "test@test.com",
  "password": "test123"
}
```

### **Frontend**
Parte da aplicação que roda no navegador e interage com usuário.

**Tecnologias:** React, Vite, CSS Modules

---

## G

### **Git**
Sistema de controle de versão distribuído.

```bash
git add .
git commit -m "feat: add feature"
git push
```

### **GitHub Actions**
Plataforma de CI/CD integrada ao GitHub.

---

## H

### **Hash**
Função que transforma dados em string fixa (usado para senhas).

```javascript
bcrypt.hash('senha123', 10) // -> $2a$10$...
```

### **Health Check**
Endpoint para verificar se servidor está funcionando.

```bash
GET /api/v1/health
# Response: { "status": "healthy" }
```

### **Hook (React)**
Funções especiais do React para adicionar funcionalidades.

```javascript
const [state, setState] = useState(0);
useEffect(() => { /* ... */ }, []);
```

### **HTTP (HyperText Transfer Protocol)**
Protocolo de comunicação web.

**Métodos:** GET, POST, PUT, DELETE, PATCH

---

## I

### **Integration Tests**
Testes que verificam integração entre módulos/sistemas.

**Exemplo:** Testar se frontend se comunica com backend

### **Issue**
Problema, bug ou tarefa a ser resolvida.

**Projeto:** 14 issues catalogadas

---

## J

### **Jest**
Framework de testes JavaScript focado em simplicidade.

```javascript
test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```

### **JSON (JavaScript Object Notation)**
Formato de dados leve e legível.

```json
{
  "title": "Filme",
  "duration": 120
}
```

### **JWT (JSON Web Token)**
Padrão para autenticação baseada em tokens.

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## K

### **Keyword (Robot Framework)**
Comando reutilizável em testes Robot Framework.

```robot
*** Keywords ***
Login With Valid Credentials
    Input Text    id=email    user@test.com
    Input Text    id=password    pass123
    Click Button    Login
```

---

## L

### **Lazy Loading**
Técnica de carregar recursos sob demanda.

```javascript
const Component = lazy(() => import('./Component'));
```

### **LCOV**
Formato de relatório de cobertura de código.

**Arquivo:** `coverage/lcov.info`

### **Localhost**
Endereço local do computador (127.0.0.1).

**Exemplo:** `http://localhost:5000`

---

## M

### **Middleware**
Função que intercepta requisições antes de chegarem ao controller.

```javascript
app.use(authenticate); // Middleware de autenticação
```

### **Model**
Camada do MVC que representa estrutura de dados.

```javascript
const movieSchema = new Schema({
  title: String,
  duration: Number
});
```

### **MongoDB**
Banco de dados NoSQL orientado a documentos.

```bash
mongosh
use cinema
db.movies.find()
```

### **Mongoose**
ODM (Object Data Modeling) para MongoDB em Node.js.

```javascript
const Movie = mongoose.model('Movie', movieSchema);
```

### **MVC (Model-View-Controller)**
Padrão arquitetural que separa aplicação em três camadas.

---

## N

### **Newman**
Executor de testes Postman via linha de comando.

```bash
newman run collection.json
```

### **NoSQL**
Bancos de dados não relacionais (MongoDB, Redis, etc).

### **npm (Node Package Manager)**
Gerenciador de pacotes do Node.js.

```bash
npm install express
npm start
```

### **Node.js**
Runtime JavaScript no servidor.

---

## O

### **ODM (Object-Document Mapping)**
Camada que mapeia objetos para documentos (Mongoose).

### **ORM (Object-Relational Mapping)**
Similar ao ODM, mas para bancos relacionais.

---

## P

### **Payload**
Dados enviados em uma requisição ou resposta.

```json
// POST /api/v1/auth/login payload
{
  "email": "user@test.com",
  "password": "senha123"
}
```

### **Playwright**
Framework de testes E2E multi-browser.

```javascript
await page.goto('http://localhost:3002');
await page.click('button');
```

### **Postman**
Ferramenta para testar APIs.

### **Props**
Propriedades passadas para componentes React.

```javascript
<MovieCard title="Filme" duration={120} />
```

---

## Q

### **Query**
Consulta ao banco de dados ou parâmetros de URL.

```javascript
// URL query: /movies?genre=acao
const genre = req.query.genre;

// MongoDB query
Movie.find({ genre: 'Ação' });
```

---

## R

### **React**
Biblioteca JavaScript para construção de interfaces de usuário.

### **Redux**
Biblioteca de gerenciamento de estado (não usada neste projeto).

### **Refactoring (Refatoração)**
Reestruturar código sem mudar comportamento.

### **Repository**
Local onde código-fonte é armazenado (GitHub).

### **REST (Representational State Transfer)**
Arquitetura para APIs web.

**Princípios:**
- Stateless
- Recursos identificados por URLs
- Usa métodos HTTP padrão

### **Robot Framework**
Framework de automação de testes baseado em keywords.

```robot
*** Test Cases ***
Login Test
    Open Browser    http://localhost:3002
    Input Text      id=email    user@test.com
```

### **Route (Rota)**
Caminho de URL mapeado para uma função.

```javascript
router.get('/movies', movieController.getAll);
```

---

## S

### **Schema**
Estrutura que define formato de dados.

```javascript
const userSchema = new Schema({
  email: { type: String, required: true, unique: true },
  password: String,
  role: { type: String, enum: ['user', 'admin'] }
});
```

### **Seed**
Preencher banco de dados com dados iniciais.

```javascript
// scripts/seed.js
await Movie.insertMany([...movies]);
```

### **Session**
Período de interação de um usuário com a aplicação.

### **Smoke Test**
Testes básicos para verificar funcionalidades críticas.

### **SPA (Single Page Application)**
Aplicação web que carrega uma única página HTML.

**Exemplo:** Cinema App frontend (React)

### **State (Estado)**
Dados que mudam ao longo do tempo em um componente.

```javascript
const [movies, setMovies] = useState([]);
```

### **Swagger**
Framework para documentação de APIs.

**URL:** `http://localhost:5000/api/v1/docs`

---

## T

### **Test Suite**
Conjunto de testes relacionados.

```javascript
describe('Movie API', () => {
  test('GET /movies', () => { /* ... */ });
  test('POST /movies', () => { /* ... */ });
});
```

### **Token**
String que representa autorização de acesso.

**Exemplo JWT:** `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`

---

## U

### **UI (User Interface)**
Interface com a qual usuário interage.

### **Unit Test**
Teste que verifica uma unidade isolada de código.

```javascript
test('sum function', () => {
  expect(sum(2, 3)).toBe(5);
});
```

### **URI/URL**
Identificador de recurso na web.

**Exemplo:** `http://localhost:5000/api/v1/movies/123`

---

## V

### **Validation (Validação)**
Verificação de dados antes de processar.

```javascript
if (!email || !password) {
  return res.status(400).json({ error: 'Campos obrigatórios' });
}
```

### **Vite**
Build tool moderno e rápido para aplicações frontend.

```bash
npm run dev  # Inicia servidor de desenvolvimento
npm run build  # Build para produção
```

---

## W

### **Webpack**
Bundler de módulos JavaScript (Vite é alternativa moderna).

### **Workspace**
Diretório raiz do projeto com todos os arquivos.

---

## X

### **XHR (XMLHttpRequest)**
API para requisições HTTP no navegador (Axios abstrai isso).

---

## Y

### **YAML**
Formato de dados legível usado em configurações.

```yaml
# docker-compose.yml
services:
  backend:
    image: node:18
```

---

## Z

### **Zero Trust**
Modelo de segurança onde nada é confiável por padrão.

---

## 📚 **Acrônimos Comuns**

| Acrônimo | Significado |
|----------|-------------|
| **API** | Application Programming Interface |
| **CRUD** | Create, Read, Update, Delete |
| **CI/CD** | Continuous Integration/Continuous Deployment |
| **CORS** | Cross-Origin Resource Sharing |
| **DOM** | Document Object Model |
| **E2E** | End-to-End |
| **HTTP** | HyperText Transfer Protocol |
| **JSON** | JavaScript Object Notation |
| **JWT** | JSON Web Token |
| **MVC** | Model-View-Controller |
| **ODM** | Object-Document Mapping |
| **ORM** | Object-Relational Mapping |
| **REST** | Representational State Transfer |
| **SPA** | Single Page Application |
| **TDD** | Test-Driven Development |
| **UI** | User Interface |
| **UX** | User Experience |

---

## 🔗 **Ver Também**

- [Architecture](Architecture.md) - Conceitos arquiteturais
- [FAQ](FAQ.md) - Perguntas frequentes
- [Troubleshooting](Troubleshooting.md) - Resolução de problemas

---

**Última atualização:** 27/10/2025  
**Total de Termos:** 100+  
**Categorias:** 26 letras
