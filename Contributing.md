# 🤝 Guia de Contribuição

> Como contribuir para o Cinema App - Quest Final

---

## 🎯 **Bem-vindo, Contribuidor!**

Obrigado por seu interesse em contribuir com o Cinema App! Este guia ajudará você a fazer contribuições efetivas e alinhadas com os padrões do projeto.

---

## 📋 **Código de Conduta**

Esperamos que todos os contribuidores:
- ✅ Sejam respeitosos e profissionais
- ✅ Aceitem feedback construtivo
- ✅ Foquem no que é melhor para a comunidade
- ✅ Mostrem empatia com outros membros

**Não é toleravel:**
- ❌ Linguagem ofensiva ou discriminatória
- ❌ Assédio de qualquer tipo
- ❌ Trolling ou comentários depreciativos
- ❌ Spam ou autopromoção excessiva

---

## 🚀 **Como Contribuir**

### **1. Encontre uma Issue para Trabalhar**

**Opção A - Issues Existentes:**
```bash
# Veja issues catalogadas
cat issues

# Ou no GitHub
https://github.com/browndark/Quest-Final/issues
```

**Opção B - Criar Nova Issue:**
1. Verifique se já não existe
2. Use template apropriado (Bug/Feature/Documentation)
3. Seja claro e detalhado

**Labels para Iniciantes:**
- `good first issue` - Bom para primeira contribuição
- `help wanted` - Ajuda bem-vinda
- `documentation` - Melhorias na documentação
- `bug` - Correção de bugs

---

### **2. Setup do Ambiente**

```bash
# 1. Fork o repositório
# Clique em "Fork" no GitHub

# 2. Clone seu fork
git clone https://github.com/SEU-USUARIO/Quest-Final.git
cd Quest-Final

# 3. Adicione upstream
git remote add upstream https://github.com/browndark/Quest-Final.git

# 4. Instale dependências
cd cinema-challenge-back
npm install

cd ../cinema-challenge-front
npm install

cd ../Jest-test
npm install

# 5. Configure .env
cp cinema-challenge-back/.env.example cinema-challenge-back/.env
# Edite com suas configurações
```

---

### **3. Crie uma Branch**

**Convenção de Nomenclatura:**
```bash
# Features
git checkout -b feature/nome-da-feature

# Bugs
git checkout -b fix/nome-do-bug

# Documentação
git checkout -b docs/nome-da-doc

# Testes
git checkout -b test/nome-do-teste

# Refactoring
git checkout -b refactor/nome-da-refatoracao
```

**Exemplos:**
```bash
git checkout -b feature/add-movie-rating
git checkout -b fix/login-timeout-issue-001
git checkout -b docs/update-installation-guide
git checkout -b test/add-unit-tests-auth
```

---

### **4. Faça Suas Mudanças**

#### **Para Código:**

**✅ DO (Faça):**
- Siga convenções de código existentes
- Escreva código limpo e legível
- Adicione comentários quando necessário
- Mantenha funções pequenas e focadas
- Use nomes descritivos

**❌ DON'T (Não Faça):**
- Misturar mudanças não relacionadas
- Deixar console.logs de debug
- Commitar código comentado
- Ignorar erros de lint
- Fazer commits muito grandes

#### **Padrões de Código:**

**JavaScript/Node.js:**
```javascript
// ✅ Bom
const getUserById = async (userId) => {
  try {
    const user = await User.findById(userId);
    if (!user) {
      throw new Error('User not found');
    }
    return user;
  } catch (error) {
    logger.error(`Error fetching user ${userId}:`, error);
    throw error;
  }
};

// ❌ Ruim
async function getuser(id) {
  let u = await User.findById(id);
  return u;
}
```

**React:**
```javascript
// ✅ Bom
const MovieCard = ({ movie }) => {
  const { title, duration, genre } = movie;
  
  return (
    <div className="movie-card">
      <h3>{title}</h3>
      <p>{duration} min | {genre}</p>
    </div>
  );
};

// ❌ Ruim
function moviecard(props) {
  return <div><h3>{props.movie.title}</h3></div>
}
```

---

### **5. Escreva Testes**

**Todos os PRs devem incluir testes!**

#### **Testes Unitários (Jest):**
```javascript
// tests/getUserById.test.js
describe('getUserById', () => {
  test('should return user when valid id provided', async () => {
    const userId = '123';
    const user = await getUserById(userId);
    
    expect(user).toBeDefined();
    expect(user._id).toBe(userId);
  });
  
  test('should throw error when user not found', async () => {
    await expect(getUserById('invalid')).rejects.toThrow('User not found');
  });
});
```

#### **Testes E2E (Cypress):**
```javascript
// cypress/e2e/movie-rating.cy.js
describe('Movie Rating Feature', () => {
  it('should allow user to rate a movie', () => {
    cy.login('user@test.com', 'password');
    cy.visit('/movies/123');
    cy.get('[data-testid="rating-stars"]').click();
    cy.get('[data-testid="submit-rating"]').click();
    cy.contains('Rating submitted successfully');
  });
});
```

---

### **6. Execute os Testes**

**Antes de commitar:**

```bash
# Jest
cd Jest-test
npm test

# Cypress (headless)
cd Cypress-test
npm run cypress:run

# Lint
npm run lint

# Formatação
npm run format
```

**Certifique-se:**
- ✅ Todos os testes passando
- ✅ Sem erros de lint
- ✅ Código formatado corretamente
- ✅ Cobertura não diminuiu

---

### **7. Commit Suas Mudanças**

**Use Conventional Commits:**

```bash
# Formato
<tipo>(<escopo>): <descrição>

[corpo opcional]

[rodapé opcional]
```

**Tipos:**
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Mudanças em documentação
- `style`: Formatação, ponto-e-vírgula, etc (sem mudança de código)
- `refactor`: Refatoração (nem fix nem feat)
- `test`: Adição ou correção de testes
- `chore`: Mudanças em build, ferramentas, etc

**Exemplos:**

```bash
# Feature
git commit -m "feat(movies): add rating system to movie cards"

# Bug fix
git commit -m "fix(auth): resolve login timeout issue #001"

# Documentação
git commit -m "docs(wiki): update installation guide with Docker setup"

# Teste
git commit -m "test(auth): add unit tests for JWT validation"

# Com corpo
git commit -m "feat(reservations): add seat selection

- Implement seat grid component
- Add seat availability check
- Update reservation model

Closes #002"
```

**Regras:**
- Use imperativo ("add" não "added" ou "adds")
- Primeira linha com máximo 72 caracteres
- Corpo com máximo 100 caracteres por linha
- Referencie issues: `Closes #123`, `Fixes #456`, `Refs #789`

---

### **8. Push e Abra Pull Request**

```bash
# Push para seu fork
git push origin feature/nome-da-feature

# Abra PR no GitHub
# https://github.com/SEU-USUARIO/Quest-Final/compare
```

**Template de Pull Request:**

```markdown
## 📋 Descrição
[Descrição clara do que foi feito]

## 🔗 Issue Relacionada
Closes #123

## 🧪 Tipo de Mudança
- [ ] 🐛 Bug fix (mudança que corrige uma issue)
- [ ] ✨ New feature (mudança que adiciona funcionalidade)
- [ ] 💥 Breaking change (fix ou feature que quebra funcionalidade existente)
- [ ] 📝 Documentation update

## ✅ Checklist
- [ ] Meu código segue os padrões do projeto
- [ ] Realizei self-review do código
- [ ] Comentei código complexo
- [ ] Atualizei documentação
- [ ] Minhas mudanças não geram novos warnings
- [ ] Adicionei testes que provam que meu fix funciona ou feature está correta
- [ ] Testes novos e existentes passam localmente
- [ ] Cobertura de código não diminuiu

## 📸 Screenshots (se aplicável)
[Adicione screenshots para mudanças visuais]

## 🧪 Como Testar
1. Clone o PR: `git fetch origin pull/ID/head:BRANCHNAME`
2. Instale dependências: `npm install`
3. Execute testes: `npm test`
4. Teste manualmente: [passos para testar]

## 📝 Notas Adicionais
[Qualquer informação adicional para reviewers]
```

---

## 🔍 **Code Review**

### **Se Você é o Autor:**

**Aguarde review:**
- ⏳ Seja paciente - reviews podem levar 1-3 dias
- 💬 Responda a comentários educadamente
- 🔄 Faça mudanças solicitadas prontamente
- ✅ Marque conversas como resolvidas quando apropriado

### **Se Você é Reviewer:**

**Forneça feedback construtivo:**
- ✅ Seja específico e objetivo
- ✅ Explique o "porquê" por trás de sugestões
- ✅ Reconheça bom trabalho
- ✅ Teste as mudanças localmente

**Template de Review:**

```markdown
## ✅ Pontos Positivos
- Código limpo e bem estruturado
- Boa cobertura de testes
- Documentação clara

## 🔍 Sugestões
1. **auth.js linha 45:** Considere extrair validação para função separada
   ```javascript
   // Sugestão
   const isValidEmail = (email) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
   ```

2. **Performance:** Adicionar índice no campo `email` pode melhorar query

## 🐛 Issues
- **movieController.js linha 120:** Falta tratamento de erro para caso de filme não encontrado

## ✅ Aprovação Condicional
Aprovado após correção das issues acima.
```

---

## 📂 **Estrutura de Arquivos**

**Onde adicionar seus arquivos:**

```
cinema-challenge-back/
├── src/
│   ├── controllers/        # Lógica de negócios
│   │   └── movieController.js
│   ├── models/             # Schemas MongoDB
│   │   └── Movie.js
│   ├── routes/             # Definição de rotas
│   │   └── movies.js
│   ├── middleware/         # Middleware Express
│   │   └── auth.js
│   └── utils/              # Utilitários
│       └── validators.js

cinema-challenge-front/
├── src/
│   ├── components/         # Componentes reutilizáveis
│   │   └── MovieCard/
│   │       ├── MovieCard.jsx
│   │       └── MovieCard.module.css
│   ├── pages/              # Páginas/Views
│   │   └── Movies.jsx
│   ├── api/                # Cliente HTTP
│   │   └── movies.js
│   ├── hooks/              # Custom hooks
│   │   └── useMovies.js
│   └── context/            # Context API
│       └── MovieContext.jsx

Jest-test/
├── tests/                  # Testes Jest
│   └── movieController.test.js

Cypress-test/
├── cypress/
│   └── e2e/                # Testes E2E
│       └── movies.cy.js

Wiki/
└── *.md                    # Documentação
```

---

## 🏆 **Boas Práticas**

### **Git**
- ✅ Commit frequentemente com mensagens claras
- ✅ Pull de upstream antes de criar branch
- ✅ Rebase ao invés de merge (quando apropriado)
- ✅ Mantenha histórico limpo

### **Código**
- ✅ DRY (Don't Repeat Yourself)
- ✅ KISS (Keep It Simple, Stupid)
- ✅ YAGNI (You Aren't Gonna Need It)
- ✅ Separation of Concerns

### **Testes**
- ✅ Escreva testes antes de código (TDD quando possível)
- ✅ Um teste = uma asserção (idealmente)
- ✅ Nomes descritivos: "should return error when email is invalid"
- ✅ AAA pattern: Arrange, Act, Assert

---

## 🎓 **Recursos para Aprender**

### **Git & GitHub**
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Conventional Commits](https://www.conventionalcommits.org/)

### **JavaScript/Node.js**
- [MDN Web Docs](https://developer.mozilla.org/)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

### **React**
- [React Documentation](https://react.dev/)
- [React Patterns](https://reactpatterns.com/)

### **Testing**
- [Jest Documentation](https://jestjs.io/)
- [Cypress Best Practices](https://docs.cypress.io/guides/references/best-practices)
- [Testing Library](https://testing-library.com/)

---

## ❓ **FAQ de Contribuição**

### **Posso trabalhar em múltiplas issues ao mesmo tempo?**
Sim, mas recomendamos focar em uma por vez para manter qualidade.

### **Meu PR foi rejeitado. E agora?**
Leia os comentários cuidadosamente, faça ajustes e resubmeta. Não desanime!

### **Posso fazer mudanças cosméticas (formatação, espaços)?**
Prefira incluir em PRs de features/fixes. PRs só de formatação são aceitos se melhorarem significativamente legibilidade.

### **Como faço para sincronizar meu fork?**
```bash
git fetch upstream
git checkout atualizacao3.0
git merge upstream/atualizacao3.0
git push origin atualizacao3.0
```

---

## 🏅 **Reconhecimento**

Contribuidores serão reconhecidos em:
- README.md (seção Contributors)
- CHANGELOG.md
- Wiki (agradecimentos)

---

## 📞 **Precisa de Ajuda?**

- 💬 [GitHub Discussions](https://github.com/browndark/Quest-Final/discussions)
- 📧 Email: [brunodecastro2909@gmail.com]


---

## 🎉 **Obrigado!**

Toda contribuição, grande ou pequena, é valiosa. Obrigado por ajudar a tornar o Cinema App melhor!

---

**Última atualização:** 27/10/2025  
**Versão:** 3.0  
**Mantenedores:** [@browndark](https://github.com/browndark)
