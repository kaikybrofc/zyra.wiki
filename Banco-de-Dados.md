# Banco de Dados

[Home](Home) | [Persistência](Persistência) | [Backfill](Backfill)

## Tecnologias

- MySQL para dados transacionais e histórico.
- Redis para cache e aceleração.

## Tabelas importantes

- `messages`, `message_media`, `message_events`
- `users`, `user_identifiers`, `user_devices`
- `groups`, `group_participants`, `group_config`

## Inicialização

- `npm run db:init`
