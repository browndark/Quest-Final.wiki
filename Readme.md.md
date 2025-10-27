# 📚 Wiki do Cinema App

Bem-vindo à documentação completa do Cinema App - Quest Final!

Esta Wiki contém toda a informação necessária para instalar, desenvolver, testar e contribuir com o projeto.

---

## 📖 **Como Usar Esta Wiki**

### **Para Iniciantes** 👋
1. Comece com [Home.md](Home.md) para visão geral
2. Siga o [Installation.md](Installation.md) para configurar
3. Leia o [FAQ.md](FAQ.md) para dúvidas comuns

### **Para Desenvolvedores** 💻
1. Entenda a [Architecture.md](Architecture.md)
2. Consulte [Backend-API.md](Backend-API.md) para endpoints
3. Veja [Frontend-Components.md](Frontend-Components.md) para componentes

### **Para QA/Testers** 🧪
1. Leia [Testing-Strategy.md](Testing-Strategy.md)
2. Execute testes seguindo guias específicos:
   - [Jest-Tests.md](Jest-Tests.md)
   - [Cypress-Tests.md](Cypress-Tests.md)
   - [Postman-Tests.md](Postman-Tests.md)
   - [Robot-Tests.md](Robot-Tests.md)
3. Consulte [Issues.md](Issues.md) para bugs conhecidos

### **Com Problemas?** 🆘
1. Verifique [FAQ.md](FAQ.md)
2. Consulte [Troubleshooting.md](Troubleshooting.md)
3. Use o [Glossary.md](Glossary.md) para termos técnicos

---

## 📂 **Estrutura da Wiki**

```
Wiki/
├── Home.md                      # 🏠 Página inicial
├── Installation.md              # 📥 Guia de instalação
├── Architecture.md              # 🏗️ Arquitetura do sistema
├── Testing-Strategy.md          # 🧪 Estratégia de testes
├── Issues.md                    # 🐛 Issues catalogadas (12 total)
├── FAQ.md                       # ❓ Perguntas frequentes (35+)
├── Troubleshooting.md           # 🔧 Resolução de problemas (30+)
├── Glossary.md                  # 📖 Glossário técnico (100+ termos)
├── Backend-API.md               # 🔌 Documentação da API (placeholder)
├── Frontend-Components.md       # ⚛️ Componentes React (placeholder)
├── Database.md                  # 🗄️ Estrutura do banco (placeholder)
├── Jest-Tests.md                # 🃏 Testes Jest (placeholder)
├── Cypress-Tests.md             # 🌲 Testes Cypress (placeholder)
├── Postman-Tests.md             # 📮 Testes Postman (placeholder)
├── Robot-Tests.md               # 🤖 Testes Robot Framework (completo)
├── Playwright-Tests.md          # 🎭 Testes Playwright (completo)
├── Environment-Variables.md     # ⚙️ Variáveis de ambiente (placeholder)
├── Docker-Setup.md              # 🐳 Configuração Docker (placeholder)
├── Deployment.md                # 🚀 Deploy em produção (placeholder)
├── Contributing.md              # 🤝 Guia de contribuição
├── Changelog.md                 # 📝 Histórico de mudanças
├── User-Guide.md                # 📖 Guia do usuário (placeholder)
├── _Index.md                    # 📑 Índice visual
└── README.md                    # 📄 Este arquivo
```

---

## 🎯 **Quick Links**

### **Começando**
- [🏠 Home](Home.md)
- [📥 Instalação](Installation.md)
- [❓ FAQ](FAQ.md)

### **Desenvolvimento**
- [🏗️ Arquitetura](Architecture.md)
- [🔌 API Backend](Backend-API.md)
- [⚛️ Componentes Frontend](Frontend-Components.md)
- [🗄️ Banco de Dados](Database.md)

### **Testes**
- [🧪 Estratégia de Testes](Testing-Strategy.md)
- [🐛 Issues (12 catalogadas)](Issues.md)
- [🃏 Jest (61 testes, 94%, 100% passando)](Jest-Tests.md)
- [🌲 Cypress (23 testes, 70% passando)](Cypress-Tests.md)
- [📮 Postman (18 testes, 28% passando)](Postman-Tests.md)
- [🤖 Robot Framework (5 testes, 100% passando)](Robot-Tests.md)
- [🎭 Playwright (3 testes, 100% passando)](Playwright-Tests.md)

### **Suporte**
- [🔧 Troubleshooting](Troubleshooting.md)
- [📖 Glossário](Glossary.md)

### **Deploy e DevOps**
- [🐳 Docker](Docker-Setup.md)
- [🚀 Deploy](Deployment.md)
- [⚙️ Variáveis de Ambiente](Environment-Variables.md)

### **Contribuindo**
- [🤝 Como Contribuir](Contributing.md)
- [📝 Changelog](Changelog.md)

---

## 📊 **Status do Projeto**

| Métrica | Valor | Status |
|---------|-------|--------|
| **Testes Totais** | 110 | ✅ |
| **Testes Passando** | 85 (77%) | ✅ |
| **Cobertura Jest** | 94.16% | ✅ |
| **Issues Críticas** | 5 | ⚠️ |
| **Issues Médias** | 5 | ⚠️ |
| **Issues Baixas** | 2 | 🟢 |
| **Total Issues** | 12 | ⚠️ |
| **Documentação** | 14 páginas | ✅ |

---

## 🔍 **Busca Rápida**

### **Instalação e Setup**
- Como instalar? → [Installation.md](Installation.md)
- Preciso de MongoDB? → [FAQ - MongoDB](FAQ.md#banco-de-dados---mongodb)
- Docker setup? → [Docker-Setup.md](Docker-Setup.md)

### **Desenvolvimento**
- Como criar endpoint? → [FAQ - Desenvolvimento](FAQ.md#desenvolvimento)
- Estrutura de pastas? → [Architecture.md](Architecture.md)
- Autenticação JWT? → [Architecture - Auth](Architecture.md#autenticação-e-autorização)

### **Testes**
- Como executar testes? → [Testing-Strategy.md](Testing-Strategy.md)
- Testes falhando? → [Issues.md](Issues.md)
- Cobertura baixa? → [Jest-Tests.md](Jest-Tests.md)

### **Problemas**
- Erro "Port in use"? → [Troubleshooting - Port](Troubleshooting.md#problema-port-5000-already-in-use)
- CORS error? → [Troubleshooting - CORS](Troubleshooting.md#problema-cors-error)
- MongoDB não conecta? → [Troubleshooting - MongoDB](Troubleshooting.md#banco-de-dados---mongodb)

---

## 🌟 **Destaques**

### **📈 Alta Cobertura de Testes**
94.16% de cobertura com Jest - 61 testes, todos passando!

### **🧪 Múltiplos Frameworks de Teste**
5 frameworks diferentes (Jest, Cypress, Postman, Robot, Playwright) com 110 testes garantindo qualidade em todas as camadas.

### **📚 Documentação Completa**
14 páginas de documentação detalhada cobrindo todos os aspectos do projeto.

### **🐛 Issues Catalogadas**
12 issues identificadas e documentadas com prioridade, impacto e solução proposta.

### **✅ Frameworks sem Issues**
Jest (61/61), Robot Framework (5/5) e Playwright (3/3) com 100% de aprovação.

---

## 🤝 **Contribuindo para a Wiki**

Encontrou algo incorreto ou quer adicionar informação?

1. Edite o arquivo Markdown correspondente
2. Siga o padrão de formatação existente
3. Use emojis para melhor legibilidade: 🎯 ✅ ⚠️ 🔴 🟡 🟢
4. Adicione links internos entre páginas
5. Atualize data de "Última atualização"

**Template de Página:**
```markdown
# 🎯 Título da Página

> Breve descrição

---

## 📋 Conteúdo

...

---

**Última atualização:** DD/MM/YYYY
```

---

## 📞 **Suporte**

- 📖 **Documentação:** Você está aqui!
- 🐛 **Bugs:** [GitHub Issues](https://github.com/browndark/Quest-Final/issues)
- 💬 **Discussões:** [GitHub Discussions](https://github.com/browndark/Quest-Final/discussions)
- 📧 **Email:** [brunodecastro2909@gmail.com]

---

## 📄 **Licença**

Este projeto é parte do **Quest Final - Programa de Formação em QA**.

---

## 🙏 **Agradecimentos**

- Equipe de desenvolvimento
- Comunidade de QA
- Contribuidores open source

---

**Wiki criada em:** 27/10/2025  
**Última atualização:** 27/10/2025  
**Versão:** 3.0  
**Branch:** atualizacao3.0  
**Total de Páginas:** 14 (10 completas, 4 placeholders)  
**Issues Catalogadas:** 12  
**Testes Documentados:** 110

---

<div align="center">

**Desenvolvido com muita dedicação para o Quest Final**

[🏠 Voltar ao Início](Home.md) | [📥 Instalação](Installation.md) | [❓ FAQ](FAQ.md)

</div>
