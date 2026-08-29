# Frontend

App React em `frontend/`, empacotado com **Vite 8**. UI de ERP (cadastros, estoque, financeiro, OS, etc.); o roteamento DEV atual cobre login e um dashboard de fumaça.

## Stack

| Item | Versão / nota |
| --- | --- |
| React | 19 |
| Vite | 8.2 (`@vitejs/plugin-react` 6) |
| Router | React Router 7 |
| HTTP | Axios |
| UI | Bootstrap 5, Lucide / react-icons |
| Extra | Recharts, jsPDF, xlsx, @hello-pangea/dnd |

Scripts: `npm run dev` (5173), `npm run build`, `npm run preview`.

## DEV: front + back juntos

`frontend/vite.config.js`:

- Porta **5173** (`strictPort`).
- Proxy `/api` → `http://127.0.0.1:8080`.
- Plugin `spring-boot`: se 8080 estiver livre, dispara `backend\mvnw.cmd spring-boot:run` (`JAVA_TOOL_OPTIONS` com tmp em `backend/.tmp`).

No DEV, `useAuth` chama `POST /api` (proxy). Fora do DEV, a API padrão é `http://localhost:8080/api` (ou `VITE_API_URL`).

## Autenticação

`frontend/src/hooks/useAuth.jsx` + `AuthProvider`.

- Token no cliente; rotas públicas/privadas em `PublicRoute` / `PrivateRoute`.
- **Só em DEV:** se não houver token, tenta login na API; se a API estiver fora, usa token dummy `dev-token` para a UI não travar. Produção **não** faz auto-login.

Páginas de auth: `/login`, `/esqueci-senha`. Login importa logo/hero em SVG (`src/assets/`).

## Rotas atuais (`AppRoutes.jsx`)

| Rota | Guard | Página |
| --- | --- | --- |
| `/login`, `/esqueci-senha` | pública | Login / esqueci senha |
| `/` | privada | redireciona para `/dashboard` |
| `/dashboard` | privada | `DashboardSmoke` |
| `/403`, `/404` | — | erros |

Há um conjunto maior de páginas em `frontend/src/pages/` (cadastros, vendas, finanças, OS, e-commerce, etc.) ainda não ligadas neste `AppRoutes`.

## Estrutura

```
frontend/src/
  routes/          AppRoutes + guards
  hooks/           useAuth
  pages/           telas por módulo
  providers/       Auth, tema, CRUD
  framework/       componentes, services (`todos/services/api.js`)
  styles/          global, layout, tema
```

Favicon: `frontend/public/favicon.svg`. Título: **ERP Tem de Tudo**.

## Publicação

Build de produção: `frontend/dist` (base `/`). Cópia para GitHub Pages: pasta `publish/` (base `/sistemaLoja/`) + workflow `.github/workflows/pages.yml`.

URL prevista: https://felipecampospaiva.github.io/sistemaLoja/

API no DEV: [[Backend]].
