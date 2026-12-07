# Serviço — Vendas / PDV

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/pedidos-venda` | `PedidoVendaController` | Pronto — filtros `desde`, `ate`, `limit`, `offset`, `estoqueLancado`, `contasLancadas` |
| `/api/pedidos-venda/por-numero` | Idem | Pronto |
| `/api/caixa` | `CaixaController` | Pronto (`?data=YYYY-MM-DD`) |
| `/api/anuncios` | Anúncios / preços | Parcial |
| `/api/dashboard-vendas` | Dashboard | Pronto |
| `/api/dashboard-expedicao` | Expedição | Pronto |
| `/api/fiscal/certificado` | `FiscalCertificadoController` | Status A1 (sem emissão SEFAZ) |

**Não há** emissão SEFAZ de NF-e/NFC-e no backend atual.

### Paginação de pedidos

Sem filtro de data, default `limit=800` (mais recentes). Com `desde`/`ate`, default até 8 000. Evita carregar ~30 k linhas de uma vez.

### Volumes lab

| Entidade | Qtd |
| --- | --- |
| Pedidos venda | 29 815 (faixa ~2025-03 → 2026-12) |
| Notas fiscais | 0 |

## Front

| Tela | Rota | Status |
| --- | --- | --- |
| PDV | `/pdv` | **Pronto** — homologado Apache `:8088` |
| Pedidos | `/vendas` | Pronto — `listarPedidosVenda({desde,ate,limit})` conforme período da UI |
| Promoções / reajuste | reajuste preços | Pronto |
| Separação / expedição / devoluções | rotas dedicadas | Pronto |
| NF-e | `/notas_fiscais` | **Parcial (UI / localStorage)** |
| NFC-e | `/notas_fiscais_consumidor` | **Parcial (UI)** |
| Caixa do dia | `/financeiro` | Pronto via `/api/caixa?data=` |

Sem seed de pedidos demo quando a API responde (mesmo vazia).

## Falta

- [ ] Emissão/autorização NF-e e NFC-e (SEFAZ)
- [ ] XML + DANFE + cancelamento / CC-e
- [ ] Integração PDV → NFC-e em uma etapa
- [ ] Cupom não fiscal / PrintNode estável
