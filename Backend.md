# Backend

Pacote Maven `com.temdetudo.erp` em `backend/`. Empacotado e executado com o wrapper (`mvnw` / `mvnw.cmd`) e o plugin `spring-boot-maven-plugin`.

## Stack

| Item | Versão / nota |
| --- | --- |
| Java | 21 (`java.version` / `maven.compiler.release`) |
| Spring Boot | 4.1.1 (`spring-boot-starter-parent`) |
| Web | `spring-boot-starter-webmvc` — porta **8080** |
| Persistência | JPA + `mysql-connector-j` — schema no MySQL, `ddl-auto=none` |
| Segurança | `spring-boot-starter-security` + JWT (JJWT 0.13) |
| Validação | `spring-boot-starter-validation` |
| Dev | DevTools, Lombok |

Entrada: `ErpApplication` (`@SpringBootApplication`). Seed de administrador: `AdminInitializer`.

Configuração: `backend/src/main/resources/application.properties` (`spring.datasource.*`, `jwt.secret`, `jwt.expiration`, `server.port`). Não versionar valores de produção.

## Segurança

`SecurityConfig` + `JwtFilter` + `JwtService`:

- Sessão **stateless**.
- CSRF desabilitado (API).
- Públicas: `/api/auth/**`, Swagger (`/swagger-ui/**`, `/v3/api-docs/**`), `/h2-console/**`.
- Demais rotas: autenticadas (Bearer JWT).

Login: `POST /api/auth/login` → token. Sessão do servlet: `server.servlet.session.persistent=false`.

## APIs (`/api`)

| Prefixo | Controller |
| --- | --- |
| `/api/auth` | Auth (login, registrar, me) |
| `/api/categorias` | Categoria |
| `/api/marcas` | Marca |
| `/api/produtos` | Produto |
| `/api/clientes` | Cliente |
| `/api/estoque` | Movimentação de estoque |
| `/api/inventario` / `/api/inventario-itens` | Inventário |
| `/api/ordens-compra` / `/api/ordens-compra-itens` | Ordem de compra |
| `/api/notas-entrada` / `/api/notas-entrada-itens` | Nota de entrada |
| `/api/contas-pagar` | Contas a pagar |
| `/api/contas-receber` | Contas a receber |
| `/api/caixa` | Caixa |
| `/api/os` | Ordem de serviço |
| `/api/os-consumo` | Consumo de OS |
| `/api/producao` | Produção |
| `/api/agenda` | Agenda |
| `/api/dashboard-geral` | Dashboard geral |
| `/api/dashboard-financeiro` | Dashboard financeiro |

Modelo de dados: [[EER]].

## Banco e scripts

- Referência de tabelas: `backend/src/main/resources/db/schema.sql`
- FKs, índices e views: `backend/src/main/resources/db/V20260829__indexes_views.sql`

Database: `temdetudo_db`.

## Testes

`backend/mvnw.cmd test`

Perfil `test` (`application-test.properties`) usa o MySQL local (não H2). `MysqlApiIntegrationTest`: login, `/api/auth/me`, produtos, CRUD de categoria.

## Build

```text
backend\mvnw.cmd -DskipTests package
```

Artefato: `backend/target/erp-0.0.1-SNAPSHOT.jar`.
