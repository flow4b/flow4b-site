# Flow4B — Site institucional

Página institucional da Flow4B (Digital Solutions), hospedada em
[flow4b.com.br](https://flow4b.com.br) via Caddy (file_server) na mesma VPS
do frilapp.

## Estrutura

- `index.html` — página única (dark tech, verde neon)
- `assets/` — símbolo, wordmark, ícones dos 4 pilares e ondas (recortados da
  arte oficial de referência)

## Deploy

A página é estática: o diretório é montado como volume no container do Caddy
(`flow4b-www:/srv/flow4b:ro` no `docker-compose.yml` do frilapp) e servida
pelo bloco `flow4b.com.br` no `Caddyfile` (certificado TLS automático via
Let's Encrypt).

## Fluxo de atualização

1. Editar `index.html` / `assets/`
2. Copiar para a VPS: `/opt/frilapp/flow4b-www/`
3. Nada mais: o Caddy serve o novo conteúdo na hora
