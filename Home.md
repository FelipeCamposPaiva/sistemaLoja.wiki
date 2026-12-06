# ERP Tem de Tudo

Sistema ERP para varejo e serviços (papelaria/gráfica): cadastros, estoque, compras, PDV, financeiro, OS/produção, e-commerce e painel de funcionários.

Monorepo: backend Java/Spring Boot + frontend React/Vite. Banco MySQL `temdetudo_db` (`ddl-auto=none`).

Branch de trabalho documentada: **`20261206`**.

## Páginas

| Página | Conteúdo |
| --- | --- |
| [[Inicio]] | Entrada da wiki + links |
| [[Goals]] | Metas, prioridades P0–P2 |
| [[Andamento]] | O que está pronto / parcial / faltando |
| [[Backend]] | Spring, JWT, catálogo `/api` |
| [[Frontend]] | Vite, rotas, proxy, stubs |
| [[EER]] | Modelo relacional |
| [[Infra-Apache]] | Proxy HTTP/HTTPS/WS, portas, deploy |

## Serviços (detalhe)

| Serviço | Wiki |
| --- | --- |
| Auth / conta | [[Servico-Auth]] |
| Cadastros | [[Servico-Cadastros]] |
| Suprimentos | [[Servico-Suprimentos]] |
| Vendas / PDV | [[Servico-Vendas]] |
| Financeiro | [[Servico-Financeiro]] |
| OS / produção | [[Servico-Servicos]] |
| Loja / vitrine | [[Servico-Loja]] |
| Dashboards | [[Servico-Dashboards]] |
| Integrações | [[Servico-Integracoes]] |
| Sistema / config | [[Servico-Sistema]] |

Código: [FelipeCamposPaiva/sistemaLoja](https://github.com/FelipeCamposPaiva/sistemaLoja) · Book no repo: pasta `book/`.

## Como rodar

1. Java 21, Maven wrapper em `backend/`, Node.js, MySQL com `temdetudo_db`.
2. Datasource/JWT em `backend/config/local.properties` (não versionado) ou `application.properties`.
3. Backend: `backend/mvnw.cmd spring-boot:run` → `http://localhost:8080`.
4. Frontend: `cd frontend && npm install && npm run dev` → `http://localhost:5173` (proxy `/api` → 8080).

No DEV, o plugin Vite sobe o Spring se a 8080 estiver livre.

Produção lab: Apache **8088** / **8443** → SPA + proxy API — ver [[Infra-Apache]].
