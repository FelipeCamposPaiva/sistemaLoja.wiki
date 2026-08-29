# ERP Tem de Tudo

Sistema ERP para varejo e serviços (papelaria/gráfica): cadastros, estoque, compras, PDV, financeiro, OS/produção, e-commerce e painel de funcionários.

Monorepo: backend Java/Spring Boot + frontend React/Vite. Banco MySQL `temdetudo_db` (`ddl-auto=none`).

## Páginas

| Página | Conteúdo |
| --- | --- |
| [[Backend]] | Spring Boot, Maven, segurança JWT, APIs |
| [[Frontend]] | Vite, rotas, proxy DEV, autenticação |
| [[EER]] | Modelo relacional, FKs, views e gaps JPA |

Código: [FelipeCamposPaiva/sistemaLoja](https://github.com/FelipeCamposPaiva/sistemaLoja)

## Como rodar

1. Java 21, Maven wrapper em `backend/`, Node.js, MySQL com `temdetudo_db`.
2. Ajuste datasource e JWT em `backend/src/main/resources/application.properties` (valores locais; não reutilize em produção).
3. Backend: `backend/mvnw.cmd spring-boot:run` → API em `http://localhost:8080`.
4. Frontend: `cd frontend && npm install && npm run dev` → UI em `http://localhost:5173` (proxy `/api` → 8080).

No DEV, o plugin Vite sobe o Spring Boot se a porta 8080 estiver livre.

Rotas `/api/auth/**` são públicas; o restante da API exige JWT.
