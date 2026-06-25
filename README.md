# Sistema de Cotação

Sistema que lê listas de estoque de fornecedores no WhatsApp, normaliza os produtos, encontra lacunas e arbitragens, e sugere ofertas — com o dono aprovando antes de qualquer envio. Operado por um usuário não técnico, via web responsivo.

> Visão completa do produto: ver `README` de análise e o PDF de modelagem do projeto.
> Plano de fases: ver `PLANO_IMPLEMENTACAO.md`.

## Stack

- TypeScript / Node 20+
- WhatsApp: Baileys 6.7.23 estável (sessão vinculada, número dedicado) — isolado em `worker`. A linha 7.x ainda está em RC; migrar quando estabilizar.
- PostgreSQL (`pg_trgm`)
- Redis + BullMQ (ciclo diário e disparo)
- API: Node + TypeScript
- Web: React + Tailwind (responsivo)

## Estrutura

```
.
├── db/migrations/      # SQL versionado (001_init.sql = schema completo)
├── worker/             # sessão WhatsApp (Baileys) + ciclo diário  [Sprint 1+]
├── api/                # API REST consumida pelo web              [Sprint 1+]
├── web/                # front responsivo (React + Tailwind)      [Sprint 1+]
├── docker-compose.yml  # Postgres + Redis para desenvolvimento
└── .env.example
```

## Rodando o banco (desenvolvimento)

```bash
cp .env.example .env
docker compose up -d            # sobe Postgres + Redis
# aplica a migração inicial:
docker compose exec -T postgres psql -U cotacao -d cotacao < db/migrations/001_init.sql
```

O banco sobe com as 15 tabelas e os índices de similaridade (`pg_trgm`).

## Próximos passos

Sprint 1 — captação: conectar o Baileys, ler as fontes selecionadas e gravar as mensagens. Ver `PLANO_IMPLEMENTACAO.md`.

## Aviso

O acesso ao WhatsApp por sessão vinculada não é oficial e fere os Termos de Uso do WhatsApp. Usar número dedicado e respeitar a disciplina de envio (intervalos, variação, parar para quem bloquear/denunciar).
