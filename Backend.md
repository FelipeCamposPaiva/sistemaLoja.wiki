# Backend

Pacote `com.temdetudo.erp` em `backend/`. Wrapper Maven + `spring-boot-maven-plugin`.

## Stack

| Item | Nota |
| --- | --- |
| Java | 21 |
| Spring Boot | 4.1.x |
| Web | porta **8080**, `server.address=0.0.0.0` |
| JPA + MySQL | `ddl-auto=none` · DB `temdetudo_db` |
| Security | JWT (JJWT), sessão stateless |
| Perfil desktop | `-Pdesktop` copia `frontend/dist` → `static` |

Entrada: `ErpApplication` / `DesktopLauncher`. Config: `application.properties` + `config/local.properties` (gitignored).

## Segurança

- Públicas (entre outras): `/api/auth/**`, vitrine/máquinas públicas, webhook WhatsApp.
- Demais: Bearer JWT (`JwtFilter`).

Login: `POST /api/auth/login` → token (fluxo 2FA quando ativo).

## Catálogo `/api` por serviço

| Serviço | Prefixo principal | Wiki |
| --- | --- | --- |
| Auth / conta | `/api/auth`, `/api/conta` | [[Servico-Auth]] |
| Cadastros | `/api/contatos`, `/clientes`, `/produtos`, `/categorias`, `/marcas`, `/maquinas`… | [[Servico-Cadastros]] |
| Suprimentos | `/api/estoque`, `/ordens-compra`, `/notas-entrada`, `/inventario`, `/giro-estoque`… | [[Servico-Suprimentos]] |
| Vendas | `/api/pedidos-venda` (filtros data/limit), `/api/caixa`, `/api/anuncios` | [[Servico-Vendas]] |
| Financeiro | `/api/contas-receber` (limit), `/contas-pagar`, `/balancete`, `/balanco-patrimonial`… | [[Servico-Financeiro]] |
| OS / produção | `/api/os`, `/orcamentos`, `/producao`, `/os-consumo` | [[Servico-Servicos]] |
| Loja | `/api/publico/vitrine` | [[Servico-Loja]] |
| Dashboards | `/api/dashboard-*` | [[Servico-Dashboards]] |
| Integrações | `/api/whatsapp`, `/api/ia`, `/api/integracoes/loja-integrada`, `/api/integracoes/shopee` | [[Servico-Integracoes]] |
| Sistema | `/api/config`, `/api/fiscal/certificado`, `/api/documentos`, `/api/auditoria`, `/api/agenda`… | [[Servico-Sistema]] |
| Migração | `/api/migracao` | [[Servico-Migracao]] |

Modelo: [[EER]]. Scripts: `backend/src/main/resources/db/schema.sql` + `V2026*.sql` (inclui `V20261206__eer_views.sql`).

## Build

```text
backend\mvnw.cmd -DskipTests package
backend\mvnw.cmd -Pdesktop -DskipTests package
backend\mvnw.cmd -DskipTests -o spring-boot:run
```

JAR: `backend/target/erp-0.0.1-SNAPSHOT.jar`. Backup: `backups/mysql/20261206/`.
