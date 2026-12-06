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

## DEV

`vite.config.js`: proxy `/api` e `/uploads` → `127.0.0.1:8080`; sobe Spring se 8080 livre.

Auth: `useAuth` + `PublicRoute` / `PrivateRoute`. Token no cliente.

## Rotas (visão)

- **Loja pública** (`LojaLayout`): `/`, `/c/:grupo`, `/produto/:id`, `/carrinho`, `/checkout`, `/conta`, `/fale`…
- **Auth:** `/login`, `/esqueci-senha`
- **ERP** (`AppLayout`): índice, dashboard, cadastros, suprimentos, vendas, finanças, OS, CRM, loja-admin, RH/ponto, preferências, ferramentas…

Mapa completo: `frontend/src/routes/AppRoutes.jsx` + menu `constants/menu.js`.

## Stub `Modulo`

Itens de menu **sem** rota explícita usam `pages/shared/Modulo.jsx` (lista em `localStorage`). Exemplos típicos: conferência de compra, contratos/cobranças de serviço, pós-venda e-commerce. Ver [[Andamento]].

## Build / deploy

```text
cd frontend
set VITE_API_URL=/api
npm run build
```

`frontend/dist` → DocumentRoot Apache e/ou perfil Maven `-Pdesktop`. Detalhes: [[Infra-Apache]].

Book: `book/02-andamento-frontend.md`.
