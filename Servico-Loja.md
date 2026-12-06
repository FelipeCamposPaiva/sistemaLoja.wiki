# Serviço — Loja / Vitrine / E-commerce

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/publico/vitrine` | `VitrinePublicaController` | Pronto (catálogo, pedido público) |
| `/api/pedidos-venda` | Pedidos gerados pela loja | Pronto |
| `/api/produtos` (+ mídia) | Catálogo autenticado | Pronto |

Pagamento: menção a Pix na montagem do pedido; **sem gateway** confirmado.

## Front — loja pública

| Rota | Status |
| --- | --- |
| Home, catálogo, produto, carrinho, checkout, conta | Pronto |
| Blog, newsletter, Instagram, galeria, promoções, fale | Parcial / conteúdo |
| Banners papelaria em `frontend/public/loja/` | Incluídos |

## Front — admin / CRM

| Área | Status |
| --- | --- |
| `/loja-admin`, `/loja-admin/:secao` | Parcial |
| `/crm` (+ perguntas) | Pronto / parcial |
| Pós-venda / custos e-commerce | **Stub** |

## Falta

- [ ] Gateway Pix/cartão + webhook de confirmação
- [ ] Reserva/baixa de estoque atômica no checkout
- [ ] Frete cotado (Correios/melhor envio) se requisito
- [ ] Substituir stubs pós-venda/custos
