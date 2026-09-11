# DevFlow

Sistema de gestão de projetos e tarefas com quadro Kanban e timer Pomodoro integrado para rastrear o tempo de trabalho de forma documentada.

## Objetivo

Organizar projetos, definir tasks e medir o tempo investido em cada uma delas usando a técnica Pomodoro. O DevFlow oferece um fluxo completo: criar projetos, organizar tarefas em um Kanban, iniciar sessões de foco e acompanhar métricas de produtividade.

## Funcionalidades

- **Autenticação:** Login com email/senha e OAuth (Google, GitHub), JWT com refresh token
- **Projetos:** CRUD de projetos com isolamento multi-tenant por usuário
- **Tasks:** Criação de tarefas vinculadas a projetos
- **Kanban:** Quadro com colunas fixas (To Do, In Progress, Done) e drag and drop
- **Pomodoro:** Timer vinculado a tasks, com persistência de sessões
- **Analytics:** Histórico de sessões e métricas de tempo por task e projeto

## Stack Técnica


| Camada         | Tecnologia                           |
| -------------- | ------------------------------------ |
| Frontend       | React 19, Vite 7, Tailwind CSS       |
| Backend        | NestJS 11                            |
| Banco de Dados | PostgreSQL                           |
| ORM            | Drizzle                              |
| Validação      | Zod                                  |
| Autenticação   | JWT, Passport (Google, GitHub OAuth) |


## Estrutura do Projeto

```
dev-flow/
├── apps/
│   ├── api/          # Backend NestJS
│   └── web/          # Frontend React + Vite
├── packages/
│   ├── shared/       # Schemas Zod e tipos compartilhados
│   └── ts-config/    # Configurações TypeScript
└── docs/             # Documentação e sprints
```

## Como Rodar

### Pré-requisitos

- Node.js 18+e
- pnpm
- PostgreSQL

### Instalação

```bash
# Instalar dependências
pnpm install

# Configurar variáveis de ambiente (criar .env em apps/api)
# DATABASE_URL=postgresql://user:password@localhost:5432/devflow
# JWT_SECRET=seu-secret
# GOOGLE_CLIENT_ID=...
# GOOGLE_CLIENT_SECRET=...
# GITHUB_CLIENT_ID=...
# GITHUB_CLIENT_SECRET=...
```

### Desenvolvimento

```bash
# Backend
pnpm --filter api run start:dev

# Frontend
pnpm --filter web run dev
```

### Build

```bash
pnpm --filter api run build
pnpm --filter web run build
```

## Documentação

A documentação do projeto, incluindo o plano de implementação em sprints, está em `[docs/](./docs/)`.

## Licença

Este projeto está sob a licença ISC. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.