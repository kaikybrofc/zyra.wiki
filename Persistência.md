# Persistência

[Home](Home) | [Banco-de-Dados](Banco-de-Dados) | [Eventos](Eventos)

## Fluxo

- Eventos chegam via Baileys.
- Stores atualizam cache e SQL.
- Backfill reprocessa lacunas históricas.

## Pontos-chave

- Persistência de mensagens e mídia.
- Persistência de dispositivos de usuários.
- Configuração por grupo em JSON (`group_config`).
