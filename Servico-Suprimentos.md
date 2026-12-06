# Serviço — Suprimentos

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/estoque` | `EstoqueMovimentacaoController` | Pronto |
| `/api/inventario`, `/api/inventario-itens` | Inventário | Pronto |
| `/api/ordens-compra`, `/api/ordens-compra-itens` | OC | Pronto |
| `/api/notas-entrada`, `/api/notas-entrada-itens` | NF entrada | Pronto |
| `/api/giro-estoque` | `GiroEstoqueController` | Pronto (branch) |
| `/api/relatorio-necessidade-compra` | `NecessidadeCompraController` | Pronto (branch) |
| `/api/dashboard-suprimentos` | Dashboard | Pronto |

## Front

| Tela | Rota | Status |
| --- | --- | --- |
| Controle / auditoria estoque | `/estoque`, `/estoque/auditoria` | Pronto |
| Inventário | `/inventario` | Pronto |
| Ordens de compra | `/pedidos_compra` | Pronto |
| Notas entrada | `/notas_entrada` | Pronto |
| Necessidade / giro / FCI | rotas dedicadas | Pronto |
| Serviços tomados | `/servicos_tomados` | Pronto |
| **Conferência de compra** | `/entrada_de_mercadorias` | **Stub (`Modulo`)** |

## Falta

- [ ] API + tela real de conferência (NF × pedido × físico)
- [ ] Devolução de compra (se distinta da devolução de venda)
- [ ] Reservas de estoque para pedidos abertos da loja
