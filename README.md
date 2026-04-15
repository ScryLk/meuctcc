# JUMEUC Tchê — Sistema de Presença e Engajamento

<p align="center">
  <img src="https://api.dicebear.com/9.x/adventurer/svg?seed=JUMEUC&backgroundColor=b6e3f4&size=120" width="120" alt="Avatar JUMEUC" />
</p>

<p align="center">
  Plataforma de presença, personalização de personagens e jogos bíblicos para grupos de jovens.
</p>

<p align="center">
  <img alt="Angular" src="https://img.shields.io/badge/Angular-21.2-DD0031?style=flat-square&logo=angular"/>
  <img alt="Fastify" src="https://img.shields.io/badge/Fastify-5.x-000000?style=flat-square&logo=fastify"/>
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-6.x-2D3748?style=flat-square&logo=prisma"/>
  <img alt="Redis" src="https://img.shields.io/badge/Redis-7.x-DC382D?style=flat-square&logo=redis&logoColor=white"/>
  <img alt="Socket.IO" src="https://img.shields.io/badge/Socket.IO-4.x-010101?style=flat-square&logo=socketdotio"/>
</p>

---

## Visão Geral

O JUMEUC Tchê é uma plataforma de engajamento para grupos de jovens construída em torno de três pilares:

- **Presença** — check-in via QR Code, sem login obrigatório
- **Identidade** — personagem customizável com DiceBear, salvo no dispositivo
- **Jogos Bíblicos** — quiz, equipes e desafios interativos usando os personagens

A experiência foi projetada para ser acessível: o jovem escaneia o QR, digita o nome, cria seu personagem e já pode participar — em menos de 60 segundos, sem cadastro, sem senha.

---

## Stack Técnica

| Camada | Tecnologia |
|--------|-----------|
| Framework frontend | Angular 21.2 (standalone components, signals) |
| Estilização | Tailwind CSS 4.2 + CVA + tailwind-merge |
| Componentes UI | Spartan NG (brain) + Zard UI (biblioteca própria) |
| Ícones | Lucide Angular + ng-icons |
| Avatares | DiceBear (`adventurer`) |
| Framework backend | Fastify 5 |
| ORM | Prisma 6 |
| Banco de dados | PostgreSQL 16 |
| Cache / Pub-Sub | Redis 7 |
| Tempo real | Socket.IO 4 |
| Testes | Vitest 4 + jsdom |
| Fonte | Inter (Google Fonts) |

---

## Estrutura do Monorepo

```
jumeuc-tche/
├── apps/
│   ├── web/                  # Frontend Angular
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── core/             # Guards, interceptors, services globais
│   │   │   │   ├── features/
│   │   │   │   │   ├── check/        # Tela de check-in
│   │   │   │   │   ├── lista-presenca/
│   │   │   │   │   ├── personagem/   # Customizador DiceBear
│   │   │   │   │   └── painel/       # Área do líder
│   │   │   │   ├── layout/           # MainLayout, Sidebar, Header
│   │   │   │   └── shared/           # Zard UI, utilitários
│   │   │   └── styles.css
│   │   └── angular.json
│   │
│   └── api/                  # Backend Fastify
│       ├── src/
│       │   ├── modules/
│       │   │   ├── checkin/
│       │   │   ├── eventos/
│       │   │   ├── membros/
│       │   │   ├── personagem/
│       │   │   └── jogos/
│       │   ├── plugins/      # Prisma, Redis, Socket.IO, CORS
│       │   └── server.ts
│       └── prisma/
│           └── schema.prisma
│
├── packages/
│   └── shared-types/         # Tipos TypeScript compartilhados
│
├── docker-compose.yml
└── package.json              # pnpm workspaces
```

---

## Rotas da Aplicação

### Públicas (participantes)

| Rota | Componente | Descrição |
|------|-----------|-----------|
| `/check` | `CheckComponent` | Check-in por nome + QR Code |
| `/lista-presenca` | `ListaComponent` | Grade de avatares em tempo real |

### Painel do líder (autenticado)

| Rota | Componente | Descrição |
|------|-----------|-----------|
| `/presencas` | `PresencaComponent` | Histórico de presenças |
| `/membros` | `MembrosComponent` | Lista de membros e frequência |
| `/eventos` | `EventosComponent` | Criar e gerenciar eventos |
| `/relatorios` | `RelatoriosComponent` | Exportar dados |
| `/configuracoes` | `ConfiguracoesComponent` | Configurações da turma |

---

## API — Endpoints

### Check-in & Presença

```
POST   /api/checkin                  Registra presença
GET    /api/presencas/:eventoId      Lista presentes com avatares
GET    /api/eventos/atual            Retorna evento ativo
```

### Personagem

```
GET    /api/personagem/:deviceId     Busca configuração do avatar
PATCH  /api/personagem/:deviceId     Salva customização
```

### Eventos (líderes)

```
POST   /api/eventos                  Cria novo evento
PATCH  /api/eventos/:id/encerrar     Encerra check-in
GET    /api/eventos/:id/qrcode       Gera QR Code
GET    /api/eventos                  Lista todos os eventos
```

### Jogos (fase 2)

```
POST   /api/jogos                    Cria sessão de jogo
PATCH  /api/jogos/:id/iniciar        Inicia o jogo
POST   /api/jogos/:id/resposta       Submete resposta
GET    /api/jogos/:id/ranking        Ranking em tempo real
```

---

## Eventos Socket.IO

| Evento | Direção | Descrição |
|--------|---------|-----------|
| `presenca:nova` | server → clients | Novo participante fez check-in |
| `acao:enviar` | client → server | Membro executa ação (cutucar, acenar) |
| `acao:recebida` | server → client | Notifica o alvo da ação |
| `evento:encerrado` | server → clients | Check-in foi fechado pelo líder |
| `jogo:pergunta` | server → clients | Nova pergunta exibida |
| `jogo:resultado` | server → clients | Resultado da rodada |
| `jogo:ranking` | server → clients | Ranking atualizado |

---

## Identidade sem Login

O sistema usa um modelo de **identidade progressiva** — nenhum cadastro é exigido.

```
Primeiro acesso
└─ Gera device_id (UUID v4) → salva em localStorage
└─ Dados do personagem salvos localmente

A cada reunião
└─ QR Code novo por evento
└─ Nome e personagem já preenchidos automaticamente
└─ Check-in em 2 toques

Futuro (opcional)
└─ Vincular device_id a WhatsApp via OTP
└─ Sincronização entre dispositivos
```

**Dados no localStorage:**

```json
{
  "jumeuc_device_id": "uuid-v4-gerado-uma-vez",
  "jumeuc_character": {
    "style": "adventurer",
    "seed": "Lucas",
    "options": {
      "hair": ["short01"],
      "hairColor": ["4a2c0a"],
      "skinColor": ["f5cfa0"],
      "eyes": ["variant04"],
      "backgroundColor": ["b6e3f4"]
    }
  }
}
```

---

## Jogos Bíblicos (Fase 2)

Todos os jogos usam o personagem DiceBear do participante como avatar jogável.

| Jogo | Descrição |
|------|-----------|
| **Quiz Bíblico** | Perguntas cronometradas, ranking ao vivo com avatares |
| **Verdade ou Consequência** | Roleta com os presentes, desafios e versículos |
| **Equipes Bíblicas** | Times automáticos, placar coletivo |
| **Caça ao Versículo** | Corrida para digitar o versículo completo primeiro |

---

## Pré-requisitos

- Node.js 22+
- pnpm 9+
- Docker + Docker Compose

---

## Como rodar localmente

```bash
# 1. Clonar o repositório
git clone https://github.com/ScryLk/jumeuc-tche.git
cd jumeuc-tche

# 2. Instalar dependências
pnpm install

# 3. Subir banco e Redis
docker-compose up -d

# 4. Configurar variáveis de ambiente
cp apps/api/.env.example apps/api/.env

# 5. Rodar migrations
pnpm --filter api prisma migrate dev

# 6. Iniciar em desenvolvimento
pnpm dev
```

A aplicação estará disponível em:
- Frontend: `http://localhost:4200`
- API: `http://localhost:3000`

---

## Variáveis de Ambiente

```env
# apps/api/.env

DATABASE_URL="postgresql://jumeuc:jumeuc@localhost:5432/jumeuc_db"
REDIS_URL="redis://localhost:6379"
PORT=3000
NODE_ENV=development

# Gerado com: openssl rand -base64 32
JWT_SECRET="your-secret-here"

# URL do frontend (para CORS)
FRONTEND_URL="http://localhost:4200"
```

---

## Testes

```bash
# Todos os testes
pnpm test

# Frontend apenas
pnpm --filter web test

# Backend apenas
pnpm --filter api test

# Com cobertura
pnpm test --coverage
```

---

## Roadmap

### Fase 1 — MVP ✦ atual
- [x] Estrutura de rotas e layout principal
- [x] Componentes Zard UI
- [x] Tela de check-in (UI)
- [x] Lista de presença com wave background
- [ ] Geração de `device_id` no primeiro acesso
- [ ] Customizador DiceBear integrado
- [ ] Persistência do personagem em localStorage + backend
- [ ] Lista de presença em tempo real (Socket.IO)
- [ ] Ações entre membros (cutucar, acenar)
- [ ] Painel básico do líder (criar evento, QR Code)

### Fase 2 — Jogos Básicos
- [ ] Quiz Bíblico em tempo real
- [ ] Banco de perguntas no painel do líder
- [ ] Ranking ao vivo com avatares
- [ ] Sistema de badges

### Fase 3 — Engajamento
- [ ] Histórico de presença por membro
- [ ] Equipes automáticas
- [ ] Relatórios para líderes

### Fase 4 — Conta Opcional
- [ ] Vincular device_id a WhatsApp (OTP)
- [ ] Sincronização entre dispositivos

---

## Licença

Projeto desenvolvido para uso interno da JUMEUC Tchê — Instituto Federal Farroupilha, Panambi-RS.

---

<p align="center">
  Feito com dedicação para a galera da JUMEUC Tchê 🎉
</p>