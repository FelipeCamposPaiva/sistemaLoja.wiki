# Serviço — Dashboards

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/dashboard-geral` | `DashboardGeralController` | Pronto |
| `/api/dashboard-vendas` | `DashboardVendasController` | Pronto |
| `/api/dashboard-financeiro` | `DashboardFinanceiroController` | Pronto (usa CR atualizadas — base grande) |
| `/api/dashboard-suprimentos` | `DashboardSuprimentosController` | Pronto |
| `/api/dashboard-expedicao` | `DashboardExpedicaoController` | Pronto |

## Front

| Rota | Status |
| --- | --- |
| `/dashboard` (+ hash `#/vendas`, `#/financas`, `#/estoque`, `#/expedicao`) | Pronto |
| `/index` (índice de módulos) | Pronto |
| Relatórios por grupo `/relatorio/:grupo` | Parcial (hub) |

Com a base ingerida (~30k pedidos / 17k CR), dashboards podem demorar no primeiro load.

## Falta

- [ ] Metas/KPIs configuráveis por período
- [ ] Exportação PDF/XLS unificada
- [ ] Cache/agregações SQL para bases grandes
