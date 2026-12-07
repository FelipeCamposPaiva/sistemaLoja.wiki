# Goals

Espelho da pasta `book/goals.md` (branch `20261206`).

## Meta da branch

1. Cadastros e estoque/compras estáveis  
2. Vendas (PDV/pedidos) e financeiro básico (CR/CP, balancete)  
3. Loja pública + admin com proxy Apache (HTTP/HTTPS)  
4. Backup MySQL versionado (zip, sem LFS)  
5. Book + wiki atualizados  
6. **Cut-over Olist ingerido + front bind à API** (feito 2026-12-06)

## Módulo “pronto”

- Tela React dedicada (não só `Modulo.jsx` / localStorage)  
- API Spring + MySQL  
- Rotas menu ↔ `AppRoutes.jsx` alinhadas  
- Fluxo listar → gravar → reler testado  
- Erros tratados na UI  

## Prioridades

| # | Goal | Motivo |
| --- | --- | --- |
| P0 | NF-e / NFC-e SEFAZ | A1 configurável; falta emissão |
| P0 | Chaves LI / Shopee + sync pedidos | Cut-over de canais |
| P0 | Conferência de compra além de stub | Fecha compra → estoque |
| P1 | Contrato de serviço (1 ativo no Tiny) | Não veio no zip Olist |
| P1 | Extrato + remessa/retorno bancário | Financeiro completo |
| P1 | Pix/cartão gateway na loja | Checkout gera pedido; pagamento limitado |
| P2 | RH/folha além do ponto | |
| P2 | WebSocket nativo no Spring | Apache já faz tunnel `/ws/` |
| P2 | Multiempresa / webhooks / PrintNode | |

Detalhe: [[Andamento]], [[Servico-Migracao]], `book/04-faltando.md`.
