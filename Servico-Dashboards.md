# Serviço — Dashboards

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/dashboard-geral` | `DashboardGeralController` | Pronto |
| `/api/dashboard-vendas` | `DashboardVendasController` | Pronto |
| `/api/dashboard-financeiro` | `DashboardFinanceiroController` | Pronto |
| `/api/dashboard-suprimentos` | `DashboardSuprimentosController` | Pronto |
| `/api/dashboard-expedicao` | `DashboardExpedicaoController` | Pronto |

## Front

| Rota | Status |
| --- | --- |
| `/dashboard` (+ hash `#/vendas`, `#/financas`, `#/estoque`, `#/expedicao`) | Pronto |
| `/index` (índice de módulos) | Pronto |
| Relatórios por grupo `/relatorio/:grupo` | Parcial (hub) |

## Falta

- [ ] Metas/KPIs configuráveis por período
- [ ] Exportação PDF/XLS unificada dos painéis
- [ ] Cache/agregações para bases grandes
