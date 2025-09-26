# 🏝️ Paradise Mods

**Paradise Mods** é uma plataforma moderna e segura para distribuição e gerenciamento de mods para Euro Truck Simulator 2 (ET2). Construída com tecnologias de ponta, oferece uma experiência premium tanto para administradores quanto para usuários finais.

![Paradise Mods](https://mocha-cdn.com/01998544-6cf1-7b12-85fe-8d0de808924a/paradise-mods-logo.png)

## ✨ Principais Funcionalidades

### 🔐 Sistema de Autenticação Seguro
- Login/logout com sessões seguras
- Controle de permissões por usuário
- Painel administrativo completo

### 🛍️ Loja Integrada
- Sistema de mods gratuitos e premium
- Integração com Nuvemshop para pagamentos
- Categorização e filtros avançados
- Sistema de busca inteligente

### 📁 Gerenciamento de Downloads
- Upload de arquivos drag & drop
- Download via URL ou upload direto
- Controle de acesso por usuário
- Sistema de permissões granular

### 👨‍💼 Painel Administrativo
- Gestão completa de usuários
- Controle de permissões por download
- Analytics e estatísticas
- Interface intuitiva e responsiva

## 🚀 Stack Tecnológica

### Frontend
- **React 19** - Interface de usuário moderna
- **TypeScript** - Tipagem estática
- **Tailwind CSS** - Estilização utilitária
- **Vite** - Build tool rápida
- **React Router** - Roteamento
- **Lucide React** - Ícones elegantes
- **Zod** - Validação de schemas

### Backend
- **Hono** - Framework web ultrarrápido
- **Cloudflare Workers** - Serverless computing
- **Cloudflare D1** - Banco de dados SQLite
- **TypeScript** - Tipagem no backend

### Integrações
- **Nuvemshop API** - Processamento de pagamentos
- **Mocha Auth** - Sistema de autenticação

## 🏗️ Arquitetura

```
src/
├── react-app/           # Frontend React
│   ├── components/      # Componentes reutilizáveis
│   ├── hooks/          # React hooks customizados
│   ├── pages/          # Páginas da aplicação
│   └── main.tsx        # Entry point
├── shared/             # Tipos e schemas compartilhados
│   ├── types.ts        # Schemas de dados
│   └── auth-types.ts   # Tipos de autenticação
└── worker/             # Backend Cloudflare Worker
    └── index.ts        # API handlers
```

## 🛠️ Configuração e Instalação

### Pré-requisitos
- Node.js 18+ 
- npm ou yarn
- Conta Cloudflare (para deploy)
- Conta Nuvemshop (para pagamentos)

### 1. Clone o repositório
```bash
git clone https://github.com/seu-usuario/paradise-mods.git
cd paradise-mods
```

### 2. Instale as dependências
```bash
npm install
```

### 3. Configure as variáveis de ambiente
```bash
cp .env.example .env.local
```

Edite o arquivo `.env.local` com suas configurações:
```env
# Nuvemshop Integration
NUVEMSHOP_API_URL=https://api.nuvemshop.com.br
NUVEMSHOP_ACCESS_TOKEN=seu_token_aqui
NUVEMSHOP_STORE_ID=sua_loja_id

# Mocha Auth (configurado automaticamente)
MOCHA_USERS_SERVICE_API_KEY=auto_generated
MOCHA_USERS_SERVICE_API_URL=auto_generated
```

### 4. Execute o projeto localmente
```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:5173`

## 📊 Banco de Dados

O sistema utiliza Cloudflare D1 (SQLite) com as seguintes tabelas principais:

- **users** - Informações dos usuários
- **downloads** - Arquivos e mods disponíveis
- **purchases** - Histórico de compras
- **user_download_permissions** - Controle de acesso
- **permission_groups** - Grupos de permissões

## 🔧 Scripts Disponíveis

```bash
npm run dev          # Inicia servidor de desenvolvimento
npm run build        # Build para produção
npm run lint         # Executa linting
npm run check        # Verifica tipos e build
npm run cf-typegen   # Gera tipos do Cloudflare
```

## 🚀 Deploy

### Cloudflare Workers

1. Instale o Wrangler CLI:
```bash
npm install -g wrangler
```

2. Faça login na Cloudflare:
```bash
wrangler login
```

3. Configure o arquivo `wrangler.jsonc` com suas informações

4. Deploy:
```bash
npm run build
wrangler deploy
```

## 🔒 Segurança

- Autenticação baseada em cookies seguros
- Validação de dados com Zod
- Sanitização de inputs
- Controle de acesso granular
- Integração segura com APIs externas

## 🎨 Design System

O projeto utiliza um design system moderno com:

- **Cores**: Gradientes purple-to-teal como identidade visual
- **Tipografia**: Inter como fonte principal
- **Componentes**: Design consistente e acessível
- **Responsividade**: Mobile-first approach
- **Animações**: Transições suaves e feedback visual

## 🤝 Contribuindo

1. Fork o projeto
2. Crie sua feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

### Diretrizes de Contribuição

- Siga o padrão de código existente
- Adicione testes para novas funcionalidades
- Mantenha a documentação atualizada
- Use commits semânticos

## 📝 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🆘 Suporte

- 📧 Email: suporte@paradisemods.com
- 💬 Discord: [Paradise Mods Community](https://discord.gg/paradisemods)
- 🐛 Issues: [GitHub Issues](https://github.com/seu-usuario/paradise-mods/issues)

## 🙏 Agradecimentos

- [Cloudflare](https://cloudflare.com) pelo hosting e infraestrutura
- [Nuvemshop](https://nuvemshop.com.br) pela integração de pagamentos
- [Mocha](https://mocha.app) pela plataforma de desenvolvimento
- Comunidade ET2 pelo feedback e sugestões

---

**Desenvolvido com ❤️ para a comunidade Euro Truck Simulator 2**
