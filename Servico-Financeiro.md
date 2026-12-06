# Serviço — Financeiro

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/contas-receber` | `ContaReceberController` (incl. boleto parcial) | Pronto / parcial boleto |
| `/api/contas-pagar` | `ContaPagarController` | Pronto |
| `/api/balancete` | `BalanceteController` | Pronto |
| `/api/balanco-patrimonial` | `BalancoPatrimonialController` | Pronto |
| `/api/bens-patrimoniais` | Ativo imobilizado | Pronto |
| `/api/financeiro-parametros` | Juros/multa | Pronto |
| `/api/caixa` | Movimento de caixa | Pronto |
| `/api/dashboard-financeiro` | Dashboard | Pronto |

## Front

| Tela | Status |
| --- | --- |
| Contas a receber / pagar | Pronto |
| Balancete / balanço | Pronto |
| Cobrança bancária | Parcial |
| Extrato bancário | Parcial |
| Juros/multa (config) | Pronto |

## Falta

- [ ] Remessa/retorno CNAB ou API bancária
- [ ] Conciliação OFX/CSV
- [ ] Fechamento de caixa com trilha de auditoria completa
- [ ] Rateio / centros de custo (se requisito)
