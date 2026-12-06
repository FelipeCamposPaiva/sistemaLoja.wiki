# Serviço — Integrações

## APIs

| Prefixo | Pacote / controller | Status |
| --- | --- | --- |
| `/api/whatsapp` | `whatsapp.WhatsappController` + Z-API | Parcial (webhook, inbox arquivo) |
| `/api/ia` | `ia.OpenAiController` | Parcial (chave + chat) |

## Front

| Área | Status |
| --- | --- |
| `/integracoes`, `/integracoes/:id` | Parcial (ChatGPT, WhatsApp…) |
| Widget ChatGPT | Parcial |
| CRM WhatsApp | Parcial |
| Importadores (`/ferramentas/importar/...`) | Parcial |

## Falta

- [ ] WebSocket nativo no Spring para push (Apache já faz proxy `/ws/`)
- [ ] Webhooks outbound assinados
- [ ] PrintNode / e-mail SMTP testados ponta a ponta
- [ ] Mais marketplaces (se requisito)
