# Infra — Apache / Deploy

## Papel

Apache Lounge **2.4.71** em `C:\Apache24` serve o build Vite e faz proxy reverso para o Spring.

## Portas

| Porta | Uso |
| --- | --- |
| 80 | Apache default (não é o ERP) |
| **8088** | HTTP ERP (SPA + proxy) |
| **8443** | HTTPS ERP (cert autoassinado `conf/ssl/erp-local.*`) |
| 8080 | Spring Boot |
| 5173 | Vite DEV (sem Apache) |

Motivo 8088/8443: `httpd.conf` já escuta 80; evita conflito e privilegio.

## Rotas Apache

| Path | Destino |
| --- | --- |
| `/` | `frontend/dist` (SPA + rewrite `index.html`) |
| `/api`, `/uploads` | `http://127.0.0.1:8080` |
| `/ws/` | `ws://127.0.0.1:8080/ws/` (tunnel; Spring ainda sem WS) |
| `/teste.html` | `ops/apache/teste-erp.html` |

Conf no repo: `ops/apache/erp-vhost.conf`, `erp-ports.conf`, `install-deploy.ps1`, `URLS.txt`.

## Deploy

```powershell
cd frontend
$env:VITE_API_URL='/api'
npm run build

cd ..\backend
.\mvnw.cmd -Pdesktop -DskipTests package

powershell -ExecutionPolicy Bypass -File ops\apache\install-deploy.ps1
```

Teste: http://127.0.0.1:8088/teste.html · App: http://127.0.0.1:8088/

## Backup MySQL

`backups/mysql/20261206/*.zip` — sem Git LFS. Restore no `README.md` da pasta.
