# ERP Tem de Tudo

Sistema ERP para varejo e serviços (papelaria/gráfica): cadastros, estoque, compras, PDV, financeiro, OS/produção, e-commerce e painel de funcionários.

Monorepo: backend Java/Spring Boot + frontend React/Vite. Banco MySQL `temdetudo_db` (`ddl-auto=none`).

Branch de trabalho: **`20261206`**. Atualizado em **2026-12-06** (noite): cut-over Olist ingerido, front ligado à API, menu Loja virtual enxuto, PDV homologado no Apache.

## Páginas

| Página | Conteúdo |
| --- | --- |
| [[Inicio]] | Entrada da wiki + links |
| [[Goals]] | Metas, prioridades P0–P2 |
| [[Andamento]] | O que está pronto / parcial / faltando |
| [[Backend]] | Spring, JWT, catálogo `/api` |
| [[Frontend]] | Vite, rotas, bind MySQL, stubs |
| [[EER]] | Modelo relacional + views |
| [[Infra-Apache]] | Proxy HTTP/HTTPS, portas, deploy |
| [[Servico-Migracao]] | Cut-over Tiny/Olist → MySQL |

## Serviços (detalhe)

| Serviço | Wiki | Snapshot lab (2026-12-06) |
| --- | --- | --- |
| Auth / conta | [[Servico-Auth]] | JWT + 2FA + token API |
| Cadastros | [[Servico-Cadastros]] | contatos **829** · clientes **807** · produtos **11 445** |
| Suprimentos | [[Servico-Suprimentos]] | estoque / OC / NF entrada |
| Vendas / PDV | [[Servico-Vendas]] | pedidos **29 815** · PDV Apache OK |
| Financeiro | [[Servico-Financeiro]] | CR **17 410** · CP **1 682** · caixa **24 735** |
| OS / produção | [[Servico-Servicos]] | OS/OP OK · contratos ainda 0 |
| Loja / vitrine | [[Servico-Loja]] | vitrine + admin enxuto |
| Dashboards | [[Servico-Dashboards]] | vendas / financeiro / estoque / expedição |
| Integrações | [[Servico-Integracoes]] | LI / Shopee / WhatsApp / IA |
| Sistema / config | [[Servico-Sistema]] | config API, fiscal A1, auditoria |
| Migração | [[Servico-Migracao]] | reingestão Olist + reconcile |

Código: [FelipeCamposPaiva/sistemaLoja](https://github.com/FelipeCamposPaiva/sistemaLoja) · Book no repo: pasta `book/`.

## Como rodar

1. Java 21, Maven wrapper em `backend/`, Node.js, MySQL com `temdetudo_db`.
2. Datasource/JWT em `backend/config/local.properties` (não versionado).
3. Backend: `backend/mvnw.cmd spring-boot:run` → `http://localhost:8080`.
4. Frontend DEV: `cd frontend && npm install && npm run dev` → `http://localhost:5173`.
5. Lab produção: Apache **8088** / **8443** → SPA + proxy API — ver [[Infra-Apache]].
