# Serviço — Financeiro

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/contas-receber` | `ContaReceberController` | Pronto — `desde`/`ate`/`status`/`limit` (default 5 000) + juros/multa |
| `/api/contas-pagar` | `ContaPagarController` | Pronto |
| `/api/balancete` | `BalanceteController` | Pronto |
| `/api/balanco-patrimonial` | `BalancoPatrimonialController` | Pronto |
| `/api/bens-patrimoniais` | Ativo imobilizado | Pronto |
| `/api/financeiro-parametros` | Juros/multa | Pronto |
| `/api/caixa` | Movimento de caixa | Pronto |
| `/api/dashboard-financeiro` | Dashboard | Pronto |

### Volumes lab

| Entidade | Qtd |
| --- | --- |
| Contas a receber | 17 410 |
| Contas a pagar | 1 682 |
| Caixa | 24 735 |

Listagem CR sem filtro **não** faz mais `findAll` completo: limita por vencimento (protege UI/juros).

## Front

| Tela | Status |
| --- | --- |
| Contas a receber / pagar | Pronto (`listarContasReceber({limit:5000})`) |
| Balancete / balanço | Pronto |
| Cobrança bancária | Parcial |
| Extrato bancário | Parcial |
| Juros/multa (config) | Pronto |
| Caixa do dia (menu financeiro) | Pronto |

## Falta

- [ ] Remessa/retorno CNAB ou API bancária
- [ ] Conciliação OFX/CSV
- [ ] Fechamento de caixa com trilha de auditoria completa
- [ ] Rateio / centros de custo (se requisito)
