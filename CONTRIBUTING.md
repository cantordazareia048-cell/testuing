# 🤝 Contributing to Paradise Mods

Obrigado por considerar contribuir para o Paradise Mods! Este documento fornece diretrizes para contribuições.

## 📋 Código de Conduta

Ao participar deste projeto, você concorda em manter um ambiente respeitoso e colaborativo. Esperamos:

- Comunicação respeitosa e construtiva
- Foco em melhorar o projeto para todos
- Respeito por diferentes perspectivas e experiências
- Ajuda mútua para aprender e crescer

## 🚀 Como Contribuir

### 1. Reportando Bugs

Se você encontrou um bug:

1. Verifique se já não existe uma issue similar
2. Abra uma nova issue com:
   - Descrição clara do problema
   - Passos para reproduzir
   - Comportamento esperado vs atual
   - Screenshots (se aplicável)
   - Informações do ambiente (browser, OS, etc.)

### 2. Sugerindo Melhorias

Para sugerir novas funcionalidades:

1. Abra uma issue com label "enhancement"
2. Descreva claramente a funcionalidade
3. Explique por que seria útil
4. Inclua mockups se possível

### 3. Contribuindo com Código

#### Configuração do Ambiente

```bash
# Clone o projeto
git clone https://github.com/seu-usuario/paradise-mods.git
cd paradise-mods

# Instale dependências
npm install

# Configure ambiente
cp .env.example .env.local
# Edite .env.local com suas configurações

# Execute localmente
npm run dev
```

#### Fluxo de Desenvolvimento

1. **Fork** o repositório
2. **Clone** seu fork
3. **Crie** uma branch para sua feature:
   ```bash
   git checkout -b feature/minha-nova-feature
   ```
4. **Faça** suas alterações
5. **Teste** suas mudanças
6. **Commit** com mensagens claras
7. **Push** para sua branch
8. **Abra** um Pull Request

#### Padrões de Código

##### TypeScript/React
- Use TypeScript para todos os arquivos
- Componentes funcionais com hooks
- Props interfaces bem definidas
- Nomes descritivos para variáveis e funções

```typescript
// ✅ Bom
interface UserProfileProps {
  user: User;
  onUpdate: (user: User) => void;
}

const UserProfile: React.FC<UserProfileProps> = ({ user, onUpdate }) => {
  // ...
};

// ❌ Evite
const UserProfile = (props: any) => {
  // ...
};
```

##### Estilização
- Use Tailwind CSS classes
- Mantenha classes organizadas (layout → spacing → colors → effects)
- Use variáveis CSS customizadas para valores complexos

```tsx
// ✅ Bom
<div className="flex items-center gap-4 p-6 bg-white rounded-xl shadow-lg hover:shadow-xl transition-shadow">

// ❌ Evite
<div className="bg-white shadow-lg p-6 flex rounded-xl gap-4 items-center hover:shadow-xl transition-shadow">
```

##### Estrutura de Arquivos
```
src/
├── react-app/
│   ├── components/       # Componentes reutilizáveis
│   │   ├── ui/          # Componentes básicos (Button, Input, etc.)
│   │   └── feature/     # Componentes específicos de funcionalidade
│   ├── hooks/           # Custom hooks
│   ├── pages/           # Componentes de página
│   ├── utils/           # Funções utilitárias
│   └── types/           # Tipos específicos do frontend
├── shared/              # Código compartilhado frontend/backend
├── worker/              # Backend (Cloudflare Worker)
└── docs/                # Documentação
```

#### Commits Semânticos

Use o padrão de commits semânticos:

```
feat: adiciona sistema de categorias para mods
fix: corrige erro de upload de arquivos grandes
docs: atualiza documentação da API
style: melhora formatação do código
refactor: reorganiza estrutura de componentes
test: adiciona testes para componente UserMenu
chore: atualiza dependências
```

#### Testes

Sempre que possível, adicione testes para suas mudanças:

```typescript
// Exemplo de teste para componente
import { render, screen } from '@testing-library/react';
import { UserMenu } from './UserMenu';

describe('UserMenu', () => {
  it('should display user name', () => {
    const user = { name: 'João Silva', email: 'joao@email.com' };
    render(<UserMenu user={user} />);
    
    expect(screen.getByText('João Silva')).toBeInTheDocument();
  });
});
```

## 🔍 Revisão de Código

Todos os Pull Requests passam por revisão. Procuramos:

### Código
- [ ] Funcionalidade implementada corretamente
- [ ] Código limpo e bem documentado
- [ ] Tipos TypeScript apropriados
- [ ] Sem vulnerabilidades de segurança
- [ ] Performance adequada

### UI/UX
- [ ] Interface responsiva
- [ ] Acessibilidade (a11y)
- [ ] Design consistente
- [ ] Feedback visual apropriado
- [ ] Estados de loading/erro tratados

### Testes
- [ ] Testes passando
- [ ] Cobertura adequada
- [ ] Casos edge contemplados

## 🏷️ Labels

Usamos labels para organizar issues e PRs:

- `bug` - Correção de bugs
- `enhancement` - Novas funcionalidades
- `documentation` - Melhorias na documentação
- `good first issue` - Bom para iniciantes
- `help wanted` - Precisamos de ajuda
- `priority:high` - Alta prioridade
- `priority:low` - Baixa prioridade
- `wip` - Work in progress

## 🎯 Áreas de Contribuição

### Frontend
- Componentes React
- Hooks customizados
- Estilização com Tailwind
- Otimização de performance
- Acessibilidade

### Backend
- APIs Hono
- Integração Nuvemshop
- Banco de dados D1
- Autenticação e segurança
- Webhooks

### Documentação
- README improvements
- API documentation
- Tutoriais
- Exemplos de código
- Traduções

### Design
- UI/UX improvements
- Ícones e ilustrações
- Design system
- Protótipos

## 🚀 Deploy e Release

- `main` branch é automaticamente deployed
- Tags semânticas para releases (`v1.0.0`)
- Changelog automático baseado em commits
- Testes obrigatórios antes do merge

## ❓ Dúvidas?

- Abra uma issue com label `question`
- Entre no nosso Discord
- Envie email para dev@paradisemods.com

## 🙏 Reconhecimento

Todos os contribuidores são reconhecidos no README e releases.

Obrigado por ajudar a tornar o Paradise Mods ainda melhor! 🎉
