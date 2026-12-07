# Serviço — Integrações

## APIs

| Prefixo | Pacote / controller | Status |
| --- | --- | --- |
| `/api/whatsapp` | `whatsapp.WhatsappController` + Z-API | Parcial (webhook, inbox arquivo) |
| `/api/ia` | `ia.OpenAiController` | Parcial (chave + chat) |
| `/api/integracoes/loja-integrada` | `LojaIntegradaController` + `LojaIntegradaClient` | Parcial — status; falta chave API painel |
| `/api/integracoes/shopee` | `ShopeeController` + `ShopeeClient` | Parcial — login/shop mapeado; falta Partner ID/Key + OAuth |
| `/api/config/**` | Tokens, webhooks, parâmetros e-commerce | Pronto / parcial |

## Marketplaces

| Canal | Estado (2026-12-06) |
| --- | --- |
| Loja Integrada | Login web ≠ API. Precisa `LI_API_KEY` + `LI_APP_KEY` (ou params ERP). Ver `ops/loja-integrada/README.md` |
| Shopee | Shop `1503625672` (`tem_de_tudovr`). Falta Open Platform Partner ID/Key + OAuth. Ver `ops/shopee/README.md` |
| Mercado Livre | Pendente |
| Nuvemshop / Google Shopping | Fora do cut-over imediato |

## Front

| Área | Status |
| --- | --- |
| `/integracoes`, `/integracoes/:id` | Parcial (ChatGPT, WhatsApp…) |
| Widget ChatGPT | Parcial |
| CRM WhatsApp | Parcial |
| Importadores (`/ferramentas/importar/...`) | Parcial |
| Menu Loja virtual: TikTok / Google Shopping / Dropshipping / Enviaí / Pagai | **Removidos** do menu (não eram cut-over) |

## Falta

- [ ] Chaves API Loja Integrada + sync pedidos/estoque
- [ ] Partner Shopee + OAuth + pull de pedidos
- [ ] Mercado Livre
- [ ] WebSocket nativo no Spring (Apache já faz proxy `/ws/`)
- [ ] Webhooks outbound assinados
- [ ] PrintNode / e-mail SMTP ponta a ponta
