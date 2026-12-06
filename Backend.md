# Backend

Pacote `com.temdetudo.erp` em `backend/`. Wrapper Maven + `spring-boot-maven-plugin`.

## Stack

| Item | Nota |
| --- | --- |
| Java | 21 |
| Spring Boot | 4.1.1 |
| Web | porta **8080**, `server.address=0.0.0.0` |
| JPA + MySQL | `ddl-auto=none` · DB `temdetudo_db` |
| Security | JWT (JJWT), sessão stateless |
| Perfil desktop | `-Pdesktop` copia `frontend/dist` → `static` |

Entrada: `ErpApplication`. Config: `application.properties` + `config/local.properties` (gitignored).

## Segurança

- Públicas (entre outras): `/api/auth/**`, vitrine/máquinas públicas, webhook WhatsApp, Swagger se habilitado.
- Demais: Bearer JWT (`JwtFilter`).

Login: `POST /api/auth/login` → token.

## Catálogo `/api` por serviço

| Serviço | Prefixo principal | Wiki |
| --- | --- | --- |
| Auth / conta | `/api/auth`, `/api/conta` | [[Servico-Auth]] |
| Cadastros | `/api/clientes`, `/produtos`, `/categorias`, `/marcas`, `/maquinas`… | [[Servico-Cadastros]] |
| Suprimentos | `/api/estoque`, `/ordens-compra`, `/notas-entrada`, `/inventario`, `/giro-estoque`… | [[Servico-Suprimentos]] |
| Vendas | `/api/pedidos-venda`, `/api/caixa`, `/api/anuncios` | [[Servico-Vendas]] |
| Financeiro | `/api/contas-receber`, `/contas-pagar`, `/balancete`, `/balanco-patrimonial`… | [[Servico-Financeiro]] |
| OS / produção | `/api/os`, `/orcamentos`, `/producao`, `/os-consumo` | [[Servico-Servicos]] |
| Loja | `/api/publico/vitrine` | [[Servico-Loja]] |
| Dashboards | `/api/dashboard-*` | [[Servico-Dashboards]] |
| Integrações | `/api/whatsapp`, `/api/ia` | [[Servico-Integracoes]] |
| Sistema | `/api/sistema`, `/api/documentos`, `/api/auditoria`, `/api/agenda`… | [[Servico-Sistema]] |

Modelo: [[EER]]. Scripts: `backend/src/main/resources/db/schema.sql` + `V2026*.sql`.

## Build

```text
backend\mvnw.cmd -DskipTests package
backend\mvnw.cmd -Pdesktop -DskipTests package
```

JAR: `backend/target/erp-0.0.1-SNAPSHOT.jar`. Backup: `backups/mysql/20261206/`.
