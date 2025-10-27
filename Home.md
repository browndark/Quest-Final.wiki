# 🎬 Cinema App - Quest Final

> Sistema completo de gerenciamento de cinema com frontend React e backend Node.js

[![Tests](https://img.shields.io/badge/tests-passing-brightgreen)](https://github.com/browndark/Quest-Final)
[![Coverage](https://img.shields.io/badge/coverage-94%25-brightgreen)](https://github.com/browndark/Quest-Final)
[![Issues](https://img.shields.io/badge/issues-14_catalogadas-blue)](https://github.com/browndark/Quest-Final/blob/atualizacao3.0/issues)

---

## 📋 **Índice da Wiki**

### **🚀 Início Rápido**
- [Instalação e Configuração](Installation.md)
- [Guia de Uso](User-Guide.md)
- [FAQ - Perguntas Frequentes](FAQ.md)

### **💻 Desenvolvimento**
- [Arquitetura do Sistema](Architecture.md)
- [Backend - API Documentation](Backend-API.md)
- [Frontend - Componentes](Frontend-Components.md)
- [Banco de Dados](Database.md)

### **🧪 Testes**
- [Estratégia de Testes](Testing-Strategy.md)
- [Testes Cypress](Cypress-Tests.md)
- [Testes Jest](Jest-Tests.md)
- [Testes Postman](Postman-Tests.md)
- [Testes Robot Framework](Robot-Tests.md)
- [Testes Playwright](Playwright-Tests.md)
- [Issues Catalogadas](Issues.md)

### **🔧 Configuração**
- [Variáveis de Ambiente](Environment-Variables.md)
- [Docker Setup](Docker-Setup.md)
- [Deploy](Deployment.md)

### **📚 Referências**
- [Glossário](Glossary.md)
- [Troubleshooting](Troubleshooting.md)
- [Changelog](Changelog.md)
- [Contribuindo](Contributing.md)

---

## 🎯 **Visão Geral do Projeto**

### **Descrição**
Cinema App é um sistema fullstack completo para gerenciamento de cinemas, incluindo:
- 🎫 Reserva de ingressos online
- 🎬 Catálogo de filmes
- 🪑 Seleção de assentos em tempo real
- 👤 Autenticação de usuários
- 🔐 Painel administrativo

### **Tecnologias Principais**

#### **Frontend**
- ⚛️ React 18 com Vite
- 🎨 CSS Modules
- 🔄 Context API para gerenciamento de estado
- 🌐 Axios para requisições HTTP

#### **Backend**
- 🟢 Node.js + Express
- 🗄️ MongoDB + Mongoose
- 🔒 JWT Authentication
- 📝 Swagger para documentação de API

#### **Testes**
- 🌲 Cypress (E2E)
- 🃏 Jest (Unit/Integration)
- 📮 Postman/Newman (API)
- 🤖 Robot Framework (Smoke/Acceptance)
- 🎭 Playwright (E2E)

---

## 📊 **Status do Projeto**

### **Cobertura de Testes**
| Framework | Testes | Passing | Coverage |
|-----------|--------|---------|----------|
| **Jest** | 61 | ✅ 61 (100%) | 94.16% |
| **Cypress** | 23 | ⚠️ 16 (70%) | Parcial |
| **Postman** | 18 | ⚠️ 5 (28%) | N/A |
| **Robot** | 5 | ✅ 5 (100%) | N/A |
| **Playwright** | 3 | ✅ 3 (100%) | N/A |

### **Issues Identificadas**
- 🔴 **Críticas:** 5 issues
- 🟡 **Médias:** 5 issues
- 🟢 **Baixas:** 2 issues

**Total:** 12 issues catalogadas ([Ver detalhes](Issues.md))

**Observação:** Jest (61 testes), Robot Framework (5 testes) e Playwright (3 testes) têm 100% de aprovação sem issues.

---

## 🚀 **Quick Start**

### **1. Clone o Repositório**
```bash
git clone https://github.com/browndark/Quest-Final.git
cd Quest-Final
```

### **2. Instale Dependências**
```bash
# Backend
cd cinema-challenge-back
npm install

# Frontend
cd ../cinema-challenge-front
npm install
```

### **3. Configure Variáveis de Ambiente**
```bash
# Backend (.env)
PORT=5000
MONGODB_URI=mongodb://localhost:27017/cinema
JWT_SECRET=your-secret-key

# Frontend (.env)
VITE_API_URL=http://localhost:5000/api/v1
```

### **4. Inicie os Servidores**
```bash
# Terminal 1 - Backend
cd cinema-challenge-back
npm start

# Terminal 2 - Frontend
cd cinema-challenge-front
npm run dev
```

### **5. Acesse a Aplicação**
- 🌐 **Frontend:** http://localhost:3002
- 🔌 **API:** http://localhost:5000/api/v1
- 📚 **Swagger Docs:** http://localhost:5000/api/v1/docs

---

## 📖 **Documentação Adicional**

### **Para Desenvolvedores**
- [Guia de Contribuição](Contributing.md)
- [Padrões de Código](Code-Standards.md)
- [Git Workflow](Git-Workflow.md)

### **Para QA/Testers**
- [Plano de Testes](Testing-Strategy.md)
- [Como Executar Testes](Running-Tests.md)
- [Reportar Bugs](Bug-Report.md)

### **Para DevOps**
- [CI/CD Pipeline](CI-CD.md)
- [Monitoramento](Monitoring.md)
- [Backup e Recovery](Backup.md)

---

## 🤝 **Contribuindo**

Contribuições são bem-vindas! Por favor, leia nosso [Guia de Contribuição](Contributing.md) antes de submeter Pull Requests.

---

## 📄 **Licença**

Este projeto é parte do Quest Final - Programa de Formação em QA.

---

## 📞 **Contato e Suporte**

- 📧 Email: [brunodecastro2909@gmail.com]
- 🐛 Issues: [GitHub Issues](https://github.com/browndark/Quest-Final/issues)
- 💬 Discussões: [GitHub Discussions](https://github.com/browndark/Quest-Final/discussions)

---

**Última atualização:** 27/10/2025  
**Versão:** 3.0  
**Branch:** atualizacao3.0
