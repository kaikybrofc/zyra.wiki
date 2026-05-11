# Eventos

[Home](Home) | [Comandos](Comandos) | [Persistência](Persistência)

## Origem

Os eventos vêm da camada do Baileys e são tratados em `src/events/register.ts`.

## Eventos comuns

- `messages.upsert`
- `messages.update`
- `messages.media-update`
- `groups.update`
- `group-participants.update`

## Objetivo

- Logar e auditar ações
- Atualizar stores
- Acionar comandos e automações
