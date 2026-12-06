# Goals

Espelho da pasta `book/goals.md` (branch `20261206`).

## Meta da branch

1. Cadastros e estoque/compras estáveis  
2. Vendas (PDV/pedidos) e financeiro básico (CR/CP, balancete)  
3. Loja pública + admin com proxy Apache (HTTP/HTTPS/WS)  
4. Backup MySQL versionado (zip, sem LFS)  
5. Book + wiki atualizados  

## Módulo “pronto”

- Tela React dedicada (não só `Modulo.jsx` / localStorage)  
- API Spring + MySQL  
- Rotas menu ↔ `AppRoutes.jsx` alinhadas  
- Fluxo listar → gravar → reler testado  
- Erros tratados na UI  

## Prioridades

| # | Goal | Motivo |
| --- | --- | --- |
| P0 | NF-e / NFC-e SEFAZ | Telas existem; falta emissão real |
| P0 | Conferência de compra + caixa além de stub | Fecha compra → estoque → caixa |
| P1 | Contratos / cobranças / NFS-e | Menu Serviços parcial |
| P1 | Extrato + remessa/retorno bancário | Financeiro completo |
| P1 | Pix/cartão gateway na loja | Checkout gera pedido; pagamento limitado |
| P2 | RH/folha além do ponto | |
| P2 | WebSocket nativo no Spring | Apache já faz tunnel `/ws/` |
| P2 | Multiempresa / webhooks / PrintNode | |

Detalhe do checklist: [[Andamento]] e `book/04-faltando.md`.
