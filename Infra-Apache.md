# Infra — Apache / Deploy

## Papel

Apache Lounge **2.4.x** em `C:\Apache24` serve o build Vite e faz proxy reverso para o Spring (via Node BFF `:3000` no lab atual, ou direto `:8080` conforme vhost).

## Portas

| Porta | Uso |
| --- | --- |
| 80 | Apache default (não é o ERP) |
| **8088** | HTTP ERP (SPA + proxy) |
| **8443** | HTTPS ERP (cert autoassinado) |
| 8080 | Spring Boot |
| 3000 | Node BFF (`ops/node-back`) |
| 5173 | Vite DEV (sem Apache) |
| 3306 | MySQL |

## Rotas Apache

| Path | Destino |
| --- | --- |
| `/` | `C:\Apache24\htdocs\erp` (SPA) |
| `/api`, `/uploads` | proxy → Node/Spring |
| `/ws/` | tunnel WS (Spring ainda sem endpoint) |
| `/health` | via Node |
| `/teste.html` | `ops/apache/teste-erp.html` |

Conf: `ops/apache/erp-vhost.conf`, `erp-ports.conf`, `install-deploy.ps1`, `URLS.txt`.

## Deploy rápido (lab)

```powershell
cd frontend
$env:VITE_API_URL='/api'
npm run build
# copiar dist → backend/target/classes/static
node ops/node-back/deploy.mjs
```

Homologado: login JWT, `/pdv`, `/financeiro` (caixa do dia) em `http://127.0.0.1:8088`.

## Backup MySQL

`backups/mysql/20261206/*.zip` — sem Git LFS. Restore no `README.md` da pasta.
