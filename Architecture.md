# 🏗️ Arquitetura do Sistema

> Visão geral da arquitetura do Cinema App - Frontend, Backend e Infraestrutura

---

## 📐 **Visão Geral**

O Cinema App segue uma arquitetura **Cliente-Servidor** com separação clara entre Frontend e Backend:

```
┌─────────────────────────────────────────────────────────────┐
│                      USUÁRIO                                │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   FRONTEND (React)                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   Pages     │  │ Components  │  │   Context   │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│  ┌─────────────┐  ┌─────────────┐                          │
│  │   Hooks     │  │     API     │                          │
│  └─────────────┘  └─────────────┘                          │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP/REST (Axios)
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                  BACKEND (Node.js/Express)                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   Routes    │→ │ Controllers │→ │   Models    │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│  ┌─────────────┐  ┌─────────────┐                          │
│  │ Middleware  │  │    Utils    │                          │
│  └─────────────┘  └─────────────┘                          │
└────────────────────┬────────────────────────────────────────┘
                     │ Mongoose ODM
                     ▼
┌─────────────────────────────────────────────────────────────┐
│                   DATABASE (MongoDB)                        │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │  Users   │ │  Movies  │ │ Sessions │ │Theaters  │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎨 **Frontend - Arquitetura React**

### **Estrutura de Diretórios**

```
cinema-challenge-front/src/
├── App.jsx                 # Componente raiz + roteamento
├── main.jsx               # Entry point do React
├── api/                   # Cliente HTTP + endpoints
│   ├── client.js          # Configuração Axios
│   ├── auth.js            # Endpoints de autenticação
│   ├── movies.js          # Endpoints de filmes
│   └── reservations.js    # Endpoints de reservas
├── components/            # Componentes reutilizáveis
│   ├── Header/
│   ├── Footer/
│   ├── MovieCard/
│   ├── SeatSelector/
│   └── ...
├── pages/                 # Páginas/Views
│   ├── Home.jsx
│   ├── Login.jsx
│   ├── Movies.jsx
│   ├── MovieDetail.jsx
│   ├── Reservation.jsx
│   └── Admin/
├── context/               # Estado global (Context API)
│   ├── AuthContext.jsx    # Autenticação
│   └── ReservationContext.jsx
├── hooks/                 # Custom hooks
│   ├── useAuth.js
│   ├── useMovies.js
│   └── useReservations.js
├── styles/                # CSS global e módulos
│   ├── global.css
│   └── variables.css
└── utils/                 # Funções utilitárias
    ├── formatters.js
    └── validators.js
```

### **Fluxo de Dados - Frontend**

```
User Interaction
      ↓
   Component
      ↓
Custom Hook (useAuth, useMovies...)
      ↓
   API Client (Axios)
      ↓
   Backend API
      ↓
Response Handler
      ↓
Context Update / Local State
      ↓
   Re-render
```

### **Tecnologias Frontend**

| Tecnologia | Propósito | Versão |
|------------|-----------|--------|
| **React** | UI Framework | 18.x |
| **Vite** | Build Tool | 4.x |
| **React Router** | Roteamento | 6.x |
| **Axios** | HTTP Client | 1.x |
| **Context API** | Estado Global | Built-in |
| **CSS Modules** | Estilização | Built-in |

---

## 🔧 **Backend - Arquitetura MVC**

### **Estrutura de Diretórios**

```
cinema-challenge-back/src/
├── index.js               # Entry point do servidor
├── config/                # Configurações
│   ├── db.js             # Conexão MongoDB
│   └── swagger.js        # Documentação API
├── controllers/           # Lógica de negócios
│   ├── authController.js
│   ├── movieController.js
│   ├── sessionController.js
│   ├── reservationController.js
│   ├── theaterController.js
│   └── userController.js
├── models/                # Schemas do MongoDB
│   ├── index.js
│   ├── User.js
│   ├── Movie.js
│   ├── Session.js
│   ├── Reservation.js
│   └── Theater.js
├── routes/                # Definição de rotas
│   ├── index.js          # Rotas principais
│   ├── auth.js
│   ├── movies.js
│   ├── sessions.js
│   ├── reservations.js
│   └── theaters.js
├── middleware/            # Middleware Express
│   ├── auth.js           # Autenticação JWT
│   ├── error.js          # Tratamento de erros
│   └── validation.js     # Validação de dados
└── utils/                 # Utilitários
    ├── logger.js
    └── helpers.js
```

### **Padrão MVC**

```
┌────────────┐
│   ROUTES   │  Define endpoints HTTP
└─────┬──────┘
      │
      ▼
┌────────────┐
│ MIDDLEWARE │  Validação, Auth, Error Handling
└─────┬──────┘
      │
      ▼
┌────────────┐
│CONTROLLERS │  Lógica de negócios
└─────┬──────┘
      │
      ▼
┌────────────┐
│   MODELS   │  Interação com Banco de Dados
└────────────┘
```

### **Fluxo de Requisição - Backend**

```
HTTP Request (POST /api/v1/auth/login)
      ↓
Route Handler (/routes/auth.js)
      ↓
Validation Middleware
      ↓
Controller (authController.login)
      ↓
Model (User.findOne...)
      ↓
Database Query (MongoDB)
      ↓
Response Handler
      ↓
HTTP Response (JSON)
```

### **Tecnologias Backend**

| Tecnologia | Propósito | Versão |
|------------|-----------|--------|
| **Node.js** | Runtime | 18.x+ |
| **Express** | Web Framework | 4.x |
| **MongoDB** | Database | 6.x |
| **Mongoose** | ODM | 7.x |
| **JWT** | Autenticação | 9.x |
| **bcryptjs** | Hashing Senhas | 2.x |
| **Swagger** | Documentação | 5.x |

---

## 🗄️ **Banco de Dados - Schema**

### **Modelo de Dados**

```
┌──────────────┐       ┌──────────────┐
│    Users     │       │   Movies     │
├──────────────┤       ├──────────────┤
│ _id          │       │ _id          │
│ email        │       │ title        │
│ password     │       │ description  │
│ name         │       │ duration     │
│ role         │       │ genre        │
│ createdAt    │       │ rating       │
└──────────────┘       │ posterUrl    │
                       └──────┬───────┘
                              │
                              │ 1:N
                              ▼
┌──────────────┐       ┌──────────────┐
│   Theaters   │       │   Sessions   │
├──────────────┤       ├──────────────┤
│ _id          │◄──────┤ _id          │
│ name         │  1:N  │ movieId      │──┐
│ capacity     │       │ theaterId    │  │
│ seats[]      │       │ startTime    │  │
└──────────────┘       │ endTime      │  │
                       │ price        │  │
                       │ available    │  │
                       └──────┬───────┘  │
                              │           │
                              │ 1:N       │
                              ▼           │
                       ┌──────────────┐  │
                       │ Reservations │  │
                       ├──────────────┤  │
                       │ _id          │  │
                       │ userId       │──┘
                       │ sessionId    │
                       │ seats[]      │
                       │ totalPrice   │
                       │ status       │
                       │ createdAt    │
                       └──────────────┘
```

### **Schemas Principais**

**User:**
```javascript
{
  email: String (unique, required),
  password: String (hashed, required),
  name: String,
  role: String (enum: ['user', 'admin']),
  createdAt: Date
}
```

**Movie:**
```javascript
{
  title: String (required),
  description: String,
  duration: Number (minutes),
  genre: String,
  rating: String,
  posterUrl: String,
  releaseDate: Date
}
```

**Session:**
```javascript
{
  movieId: ObjectId (ref: 'Movie'),
  theaterId: ObjectId (ref: 'Theater'),
  startTime: Date,
  endTime: Date,
  price: Number,
  availableSeats: Number
}
```

**Reservation:**
```javascript
{
  userId: ObjectId (ref: 'User'),
  sessionId: ObjectId (ref: 'Session'),
  seats: [String],
  totalPrice: Number,
  status: String (enum: ['pending', 'confirmed', 'cancelled']),
  createdAt: Date
}
```

---

## 🔐 **Autenticação e Autorização**

### **Fluxo de Autenticação JWT**

```
1. Login Request
   POST /api/v1/auth/login
   { email, password }
         ↓
2. Validação de Credenciais
   bcrypt.compare(password, hashedPassword)
         ↓
3. Geração de Token JWT
   jwt.sign({ userId, role }, secret, { expiresIn: '24h' })
         ↓
4. Response com Token
   { token, user: { id, email, name, role } }
         ↓
5. Cliente armazena token (localStorage/Context)
         ↓
6. Requisições subsequentes incluem token
   Headers: { Authorization: 'Bearer <token>' }
         ↓
7. Middleware valida token
   jwt.verify(token, secret)
         ↓
8. Acesso concedido/negado
```

### **Níveis de Autorização**

| Rota | Público | Autenticado | Admin |
|------|---------|-------------|-------|
| GET /movies | ✅ | ✅ | ✅ |
| POST /auth/login | ✅ | ✅ | ✅ |
| POST /reservations | ❌ | ✅ | ✅ |
| GET /reservations/my | ❌ | ✅ | ✅ |
| POST /movies | ❌ | ❌ | ✅ |
| DELETE /movies/:id | ❌ | ❌ | ✅ |
| GET /users | ❌ | ❌ | ✅ |

---

## 🚀 **Deploy e Infraestrutura**

### **Ambientes**

```
┌─────────────────────────────────────────────┐
│  DEVELOPMENT (Local)                        │
│  - Frontend: localhost:3002                 │
│  - Backend: localhost:5000                  │
│  - MongoDB: localhost:27017                 │
└─────────────────────────────────────────────┘
         ↓ (git push)
┌─────────────────────────────────────────────┐
│  STAGING (Opcional)                         │
│  - Testes de integração                     │
│  - Validação antes de produção              │
└─────────────────────────────────────────────┘
         ↓ (deploy)
┌─────────────────────────────────────────────┐
│  PRODUCTION                                 │
│  - Frontend: Vercel/Netlify                 │
│  - Backend: Heroku/Railway/Render           │
│  - MongoDB: MongoDB Atlas                   │
└─────────────────────────────────────────────┘
```

Ver [Deployment](Deployment.md) para detalhes.

---

## 🧪 **Arquitetura de Testes**

```
┌─────────────────────────────────────────────┐
│         PIRÂMIDE DE TESTES                  │
│                                             │
│              /\     E2E Tests               │
│             /  \    (Cypress, Playwright)   │
│            /────\                           │
│           /      \  Integration Tests       │
│          /        \ (Postman, Robot)        │
│         /──────────\                        │
│        /            \ Unit Tests            │
│       /              \ (Jest)               │
│      /────────────────\                     │
│                                             │
└─────────────────────────────────────────────┘
```

**Distribuição de Testes:**
- **Unit Tests (Jest):** 61 testes - Funções, componentes isolados
- **Integration Tests (Postman):** 18 testes - Endpoints API
- **E2E Tests (Cypress):** 23 testes - Fluxos completos de usuário
- **Smoke Tests (Robot):** 5 testes - Funcionalidades críticas
- **E2E Tests (Playwright):** Testes cross-browser

Ver [Testing Strategy](Testing-Strategy.md) para detalhes.

---

## 📊 **Monitoramento e Logs**

### **Logging**

```javascript
// Backend logging levels
{
  error: "Erros críticos",
  warn: "Avisos",
  info: "Informações gerais",
  debug: "Debug detalhado"
}
```

### **Métricas Monitoradas**

- ⏱️ **Response Time:** Tempo de resposta das APIs
- 💾 **Database Performance:** Query time, conexões ativas
- 🔒 **Auth Failures:** Tentativas de login falhas
- 🐛 **Error Rate:** Taxa de erros por endpoint
- 📈 **Traffic:** Requisições por minuto/hora

---

## 🔄 **Escalabilidade**

### **Estratégias Futuras**

1. **Horizontal Scaling:** Múltiplas instâncias do backend
2. **Load Balancer:** Distribuição de carga (Nginx)
3. **Cache Layer:** Redis para sessões e dados frequentes
4. **CDN:** Servir assets estáticos
5. **Database Sharding:** Particionamento de dados

---

## 📚 **Documentos Relacionados**

- [Backend API Documentation](Backend-API.md)
- [Frontend Components](Frontend-Components.md)
- [Database Schema](Database.md)
- [Deployment Guide](Deployment.md)

---

**Última atualização:** 27/10/2025
