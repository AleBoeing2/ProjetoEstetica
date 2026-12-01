# CLAUDE.md — Gestão Estética

Contexto do projeto para o Claude Code. Responda sempre em português do Brasil.

## O que é

Sistema de gestão para um centro estético feminino, **operado por uma única pessoa (a própria esteticista)**,
muitas vezes pelo celular, entre um atendimento e outro. Fase atual: **versão de teste das regras de negócio**
(roda só localmente; produção ainda não).

Módulos: agenda de clientes, CRM com lembretes e contatos, contas a pagar e a receber, fluxo de caixa.

## Stack

- Backend: Java 25, Spring Boot 4.1, Spring Modulith 2.1 (monólito modular), Maven (`backend/`)
- Banco: PostgreSQL 18, migrações Flyway em `backend/src/main/resources/db/migration`
- API REST JSON em `/api/v1`, JWT (Spring Security OAuth2 Resource Server), erros RFC 9457
- Front-end: React + TypeScript com Vite em `frontend/` (AINDA NÃO CRIADO, só README)
- Dev: `docker compose up -d` na raiz (PostgreSQL + Mailpit em http://localhost:8025)
- Produção (futuro): VPS KVM Hostinger, Docker Compose, Nginx + Let's Encrypt (`infra/`)
- O desenvolvedor usa Windows, IntelliJ IDEA e Git Bash

## Comandos

- Testes: `cd backend && ./mvnw verify` (precisa do Docker rodando — Testcontainers)
- Só regras de domínio: `./mvnw test -Dtest=TituloTest,AgendamentoTest`
- Fronteiras de módulos: `./mvnw test -Dtest=ModularidadeTest`
- Rodar: `./mvnw spring-boot:run` (perfil dev; login admin@clinica.local / admin12345)
- Swagger: http://localhost:8080/swagger-ui.html

## Arquitetura (regras que não podem ser quebradas)

- Pacote base `br.com.clinica.estetica`. Cada subpacote direto é um módulo:
  `shared` (aberto), `config`, `identidade`, `cadastros`, `agenda`, `crm`, `notificacao`, `financeiro`, `caixa`.
- Raiz do módulo = API pública (interfaces e eventos). Subpacotes `domain/`, `app/`, `web/`, `infra/` são internos.
  Um módulo NUNCA importa subpacote de outro. `ModularidadeTest` precisa ficar verde.
- Comunicação entre módulos por eventos (`@ApplicationModuleListener`), sempre idempotentes:
  `AgendamentoCriado`/`AgendamentoCancelado`/`AtendimentoConcluido` (agenda) → crm e financeiro;
  `ParcelaBaixada` (financeiro) → caixa.
- Entre módulos, referência só por id (UUID), nunca relação JPA.
- Regras de negócio ficam nas entidades (`Agendamento.cancelar()`, `Parcela.baixar()`), não nos controllers.
- Dinheiro: `BigDecimal` / `NUMERIC(14,2)`. Datas: `timestamptz` em UTC; fuso America/Sao_Paulo via `Clock` injetado.
- `ddl-auto: validate`: toda mudança de schema é uma nova migração `V2__...`, `V3__...`. Nunca editar migração aplicada.
- Financeiro e caixa nunca apagam registros: cancelamento muda status; correção é lançamento de ajuste.
- Conflito de agenda garantido no banco (constraint `EXCLUDE USING gist` em `agendamento`).
- DTOs (records) separados das entidades; a API nunca expõe entidade JPA.
- LGPD: anamnese é dado sensível; nunca logar dados pessoais; lembretes só para quem deu opt-in.

## Situação atual

- Backend gerado e sincronizado com o GitHub. Migração V1 testada em PostgreSQL real.
- Testes manuais seguem o guia "Passo a passo para testar o sistema" (Etapas 1 a 7).
- WhatsApp em modo simulado (sem provedor configurado).

## Pendências decididas, mas AINDA NÃO aplicadas (só fazer quando pedido)

1. Ação única "Concluir e receber" (conclui o atendimento e dá baixa com a forma de pagamento).
2. Caixa diário opcional (pagamentos já entram no fluxo sem sessão aberta).
3. Refresh token / sessão mais longa no celular.
4. Front-end React mobile-first (PWA): tela "Hoje", agenda, clientes, financeiro, caixa.
   Antes do código: protótipo visual das telas.
5. Futuro: link de agendamento online para as clientes; salas, pacotes de sessões, fornecedores, plano de contas.

## Como trabalhar neste projeto

- Mudanças pequenas, uma de cada vez; rodar os testes depois de cada uma.
- Explicar o que vai mudar antes de editar quando a mudança envolver mais de um módulo.
- O desenvolvedor conhece HTML, CSS e JS e está aprendendo React: comentar o código do front-end de forma didática.
