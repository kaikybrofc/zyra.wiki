# Configuração

[Home](Home) | [Instalação](Instalação) | [Comandos](Comandos)

## Variáveis principais

- `WA_CONNECTION_ID`: identificador da conexão.
- `MYSQL_URL`: conexão com MySQL.
- `WA_REDIS_URL`: conexão com Redis (opcional).
- `WA_COMMAND_PREFIX`: prefixo de comando.
- `WA_MEDIA_AUTO_DOWNLOAD`: habilita download automático de mídia.

## Boas práticas

- Use valores diferentes de `WA_CONNECTION_ID` por ambiente.
- Não commite `.env`.
- Ative logs apropriados em produção.
