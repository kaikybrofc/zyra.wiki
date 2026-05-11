# Produção

[Home](Home) | [Instalação](Instalação) | [Troubleshooting](Troubleshooting)

## Execução com PM2

- Iniciar: `npm run pm2:start`
- Reiniciar com build: `npm run pm2:restart`
- Logs: `npm run pm2:logs`

## Recomendações

- Monitorar uso de memória e restart count.
- Rodar `pm2 update` para alinhar daemon e CLI.
- Manter rotina de backup do MySQL.
