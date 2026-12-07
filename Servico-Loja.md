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
| Banners em `frontend/public/loja/` | Incluídos |

## Front — admin (`/loja-admin`)

Menu **Loja virtual** enxugado em 2026-12-06. Removidos:

- Início / Visão de Negócio (duplicam ERP)
- Listar/Criar pedidos e produtos, Importar, Preços segmentados, Categorias, Marcas, Grades, Lixeira
- Clientes / Notas fiscais (já no ERP)
- Canais de vendas (TikTok, Google Shopping)
- Financeiro SaaS (Planos, Dados pagamento, Faturas)
- Dropshipping, Enviaí, Pagai

Mantidos (entre outros): Marketing, Soluções, Personalize, Configurações, Hub de Canais, Ver a loja, Relatório; em Vendas só *Link de carrinho*; em Produtos só *Avaliações*.

| Área | Status |
| --- | --- |
| `/loja-admin`, `/loja-admin/:secao` | Parcial (seções restantes) |
| `/crm` (+ perguntas) | Pronto / parcial |
| Pós-venda / custos e-commerce | **Stub** |

## Falta

- [ ] Gateway Pix/cartão + webhook de confirmação
- [ ] Reserva/baixa de estoque atômica no checkout
- [ ] Frete cotado (se requisito)
- [ ] Substituir stubs pós-venda/custos
