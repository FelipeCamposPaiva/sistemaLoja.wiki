# Frontend

App React em `frontend/` (Vite 8). ERP completo + loja pública.

## Stack

| Item | Nota |
| --- | --- |
| React | 19 |
| Vite | 8 · porta DEV **5173** |
| Router | React Router 7 |
| HTTP | Axios · `VITE_API_URL` (prod: `/api`) |
| UI | Bootstrap 5, Lucide, Recharts, jsPDF, xlsx |

## Bind com a base ingerida (2026-12-06)

| Serviço front | API | Comportamento |
| --- | --- | --- |
| `clientes.service` | `/contatos` → fallback `/clientes` | Preferência tabela `contatos` |
| `pedidoVenda.service` | `/pedidos-venda?desde&ate&limit` | Sem seed demo sobre API |
| `contaReceber.service` | `/contas-receber?limit` | Limite para listas grandes |
| `produto.service` | `/produtos` | Já API |

Telas: `ClientesFornecedores`, `PedidoVenda` (recarrega ao mudar período), `ContasReceber`.

## DEV

`vite.config.js`: proxy `/api` e `/uploads` → `127.0.0.1:8080`; sobe Spring se 8080 livre.

Auth: `useAuth` + `PublicRoute` / `PrivateRoute`. Token no cliente.

## Rotas (visão)

- **Loja pública** (`LojaLayout`): `/`, `/c/:grupo`, `/produto/:id`, `/carrinho`, `/checkout`, `/conta`, `/fale`…
- **Auth:** `/login`, `/esqueci-senha`
- **ERP** (`AppLayout`): índice, dashboard, cadastros, suprimentos, vendas, finanças, OS, CRM, loja-admin, RH/ponto, preferências…

Mapa: `frontend/src/routes/AppRoutes.jsx` + menu `constants/menu.js` (Loja virtual enxuta — ver [[Servico-Loja]]).

## Stub `Modulo`

Itens sem rota explícita usam `pages/shared/Modulo.jsx` (lista em `localStorage`). Exemplos: conferência de compra, contratos/cobranças de serviço, pós-venda e-commerce. Ver [[Andamento]].

## Build / deploy

```text
cd frontend
set VITE_API_URL=/api
npm run build
# espelhar em backend/target/classes/static e
node ops/node-back/deploy.mjs   # → C:\Apache24\htdocs\erp
```

Detalhes: [[Infra-Apache]]. Book: `book/02-andamento-frontend.md`.
