# Andamento

Resumo de `book/02`–`04` e da base pós-cut-over (**2026-12-06**).

## Frontend

| Módulo | Status | Notas |
| --- | --- | --- |
| Cadastros | Pronto (bind DB) | `/contatos` via `/api/contatos` (fallback `/api/clientes`); sem seed por cima da API |
| Suprimentos | Avançado | Conferência de compra = **stub** (`Modulo`) |
| Vendas / PDV | Pronto + parcial fiscal | Pedidos com filtro `desde`/`ate`/`limit`; PDV homologado em `:8088` |
| Financeiro | Pronto (lista limitada) | CR com `limit` (default 5 000) para não travar a UI |
| OS / produção / orçamentos | Pronto | |
| Contratos / cobranças serviço | **Stub** | Tabela `contratos_servico` ainda 0 |
| Loja pública | Pronto / parcial pagamento | |
| Loja admin (`/loja-admin`) | Enxuto | Removidos Dropshipping/Enviaí/Pagai, Financeiro SaaS, Canais TikTok/Google, listagens duplicadas |
| RH / ponto | Parcial | |
| Configurações | Misto | Token API / webhooks / params via `/api/config` |

**Atenção:** rotas de menu sem `<Route>` explícita caem em `Modulo.jsx` (CRUD em `localStorage`) — **não** é backend.

## Backend

Controllers sólidos: auth, **contatos**, clientes, produtos, estoque, OC, NF entrada, pedidos (paginação), caixa, CR/CP, balancete/balanço, OS, orçamento, produção, máquinas, vitrine, dashboards, giro, necessidade compra, apagar dados, documentos, migracao/cut-over, fiscal certificado, Loja Integrada, Shopee, WhatsApp, OpenAI, config.

**Faltando:** emissão SEFAZ, gateway pagamento, WS Spring, CNAB completo, contratos/cobranças serviço, conferência compra, multiempresa real, chaves API LI/Shopee Open Platform.

## Volumes ingeridos (lab)

| Entidade | Qtd |
| --- | --- |
| Contatos | 829 |
| Clientes (legado) | 807 |
| Produtos | 11 445 |
| Pedidos venda | 29 815 |
| Contas a receber | 17 410 |
| Contas a pagar | 1 682 |
| Caixa | 24 735 |
| Notas fiscais | 0 (só UI) |
| Contratos serviço | 0 |

## Por serviço

[[Servico-Auth]] · [[Servico-Cadastros]] · [[Servico-Suprimentos]] · [[Servico-Vendas]] · [[Servico-Financeiro]] · [[Servico-Servicos]] · [[Servico-Loja]] · [[Servico-Dashboards]] · [[Servico-Integracoes]] · [[Servico-Sistema]] · [[Servico-Migracao]] · [[Infra-Apache]]
