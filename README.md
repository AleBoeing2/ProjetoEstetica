# Gestão Estética

Sistema de gestão para centro estético: **agenda de atendimentos**, **CRM de clientes**, **contas a pagar e a receber** e **fluxo de caixa**. Desenvolvido para ser operado por uma única pessoa, principalmente pelo celular.

## Stack

| Camada | Tecnologia |
|---|---|
| Backend | Java 25 + Spring Boot 4.1, Spring Modulith 2.1 |
| Banco | PostgreSQL 18, migrações Flyway |
| API | REST JSON, JWT (OAuth2 Resource Server), erros RFC 9457 |
| Frontend | React 19 + TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Infra (produção) | Docker Compose, VPS KVM, Nginx + Let's Encrypt |

## Estrutura

```
gestao-estetica/
├── backend/                    API Spring Boot (monólito modular)
│   └── src/main/java/br/com/clinica/estetica/
│       ├── shared/             utilitários compartilhados (aberto a todos os módulos)
│       ├── config/             OpenAPI, relógio
│       ├── identidade/         usuários, autenticação, JWT
│       ├── cadastros/          serviços e profissionais
│       ├── agenda/             agendamentos e status de atendimento
│       ├── crm/                clientes, interações, lembretes e tarefas
│       ├── notificacao/        envio por e-mail e WhatsApp
│       ├── financeiro/         contas a pagar/receber, parcelas
│       └── caixa/              sessão de caixa e fluxo de caixa
│
├── frontend/                   SPA mobile-first (ver frontend/README.md)
│
├── infra/                      Configurações de produção
│   ├── docker-compose.prod.yml
│   ├── nginx/
│   └── scripts/
│
├── docs/adr/                   Decisões de arquitetura
├── .github/workflows/          CI e deploy
└── docker-compose.yml          Ambiente de desenvolvimento (PostgreSQL + Mailpit)
```

### Arquitetura do backend

Cada subpacote direto de `br.com.clinica.estetica` é um módulo independente:

- **Raiz do módulo** — API pública: interfaces e eventos (`AgendamentoCriado`, `ParcelaBaixada`…)
- **Subpacotes internos** — `domain/`, `app/`, `web/`, `infra/`

Módulos se comunicam por eventos (`@ApplicationModuleListener`), sempre idempotentes. Referências entre módulos usam apenas IDs (UUID), nunca relações JPA diretas.

## Rodando localmente

**Pré-requisitos:** JDK 25, Docker Desktop, Node.js 20+

```bash
# 1. Banco de dados e e-mail de desenvolvimento
docker compose up -d

# 2. Backend (pasta backend/)
./mvnw spring-boot:run

# 3. Frontend (pasta frontend/, em outro terminal)
npm install
npm run dev
```

- API: http://localhost:8080
- Frontend: http://localhost:5173
- Mailpit (e-mails): http://localhost:8025
- Swagger: http://localhost:8080/swagger-ui.html

**Testes:** `./mvnw verify` (requer Docker rodando — usa Testcontainers)
