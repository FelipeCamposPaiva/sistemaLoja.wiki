# Andamento

Resumo de `book/02-andamento-frontend.md` e `book/03-andamento-backend.md` (2026-12-06).

## Frontend

| Módulo | Status |
| --- | --- |
| Cadastros (contatos, produtos, marcas, máquinas…) | Avançado / pronto |
| Suprimentos (estoque, OC, NF entrada, giro, FCI…) | Avançado; **conferência = stub** (`Modulo`) |
| Vendas (PDV, pedidos, expedição) | Avançado; **NF-e/NFC-e = parcial** |
| Financeiro (CR/CP, balancete, balanço) | Parcial; cobrança/extrato limitados |
| OS / produção / orçamentos | Pronto na UI+API |
| Contratos / cobranças serviço | **Stub** |
| Loja pública + CRM | Pronto / parcial admin |
| RH / ponto | Parcial (ponto ok; folha incompleta) |
| Configurações | Misto (apagar dados ok; PrintNode/webhooks parciais) |

**Atenção:** rotas de menu sem `<Route>` explícita caem em `Modulo.jsx` (CRUD em `localStorage`) — **não** é backend.

## Backend

Controllers sólidos: auth, clientes, produtos, estoque, OC, NF entrada, pedidos, caixa, CR/CP, balancete/balanço, OS, orçamento, produção, máquinas, vitrine, dashboards, giro, necessidade compra, apagar dados, documentos, WhatsApp, OpenAI.

**Faltando:** SEFAZ, gateway pagamento, WS Spring, CNAB completo, contratos/cobranças serviço, conferência compra, multiempresa real.

## Por serviço

Ver páginas [[Servico-Auth]] … [[Servico-Sistema]] e [[Infra-Apache]].
