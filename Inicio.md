# Início

Wiki do **ERP Tem de Tudo** (`sistemaLoja`).

Atualização: **2026-12-06** · branch [`20261206`](https://github.com/FelipeCamposPaiva/sistemaLoja/tree/20261206).

## Comece por

- [[Home]] — visão geral, volumes e como rodar
- [[Goals]] — o que falta para “terminar”
- [[Andamento]] — status front/back
- [[Servico-Migracao]] — cut-over Olist
- [[Backend]] / [[Frontend]] / [[EER]] / [[Infra-Apache]]
- Serviços detalhados no [[_Sidebar|menu lateral]]

## Book no código

Pasta `book/` no repositório (`index.md`, `goals.md`, andamento front/back, infra).

## Ambiente lab

| Porta | Uso |
| --- | --- |
| 5173 | Vite DEV |
| 8080 | Spring Boot |
| 3000 | Node BFF |
| 8088 / 8443 | Apache (HTTP/HTTPS) |
| 3306 | MySQL `temdetudo_db` |

Backup zip: `backups/mysql/20261206/` (sem LFS).
