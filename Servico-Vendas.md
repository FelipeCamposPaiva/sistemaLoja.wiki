# Serviço — Vendas / PDV

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/pedidos-venda` | `PedidoVendaController` | Pronto (pedido, expedição, baixa estoque) |
| `/api/caixa` | `CaixaController` | Pronto |
| `/api/anuncios` | Anúncios / preços | Parcial |
| `/api/dashboard-vendas` | Dashboard | Pronto |
| `/api/dashboard-expedicao` | Expedição | Pronto |

**Não há** controller SEFAZ de NF-e/NFC-e no backend atual.

## Front

| Tela | Rota | Status |
| --- | --- | --- |
| PDV | `/pdv` | Pronto |
| Pedidos | `/vendas` | Pronto |
| Promoções / reajuste | `/relatorio_produtos_lista_precos?reajustar_precos=1` | Pronto |
| Separação / expedição / devoluções | rotas dedicadas | Pronto |
| NF-e | `/notas_fiscais` | **Parcial (UI)** |
| NFC-e | `/notas_fiscais_consumidor` | **Parcial (UI)** |

## Falta

- [ ] Emissão/autorização NF-e e NFC-e (SEFAZ)
- [ ] XML + DANFE + cancelamento / CC-e
- [ ] Integração PDV → NFC-e em uma etapa
- [ ] Cupom não fiscal / impressão PrintNode estável
