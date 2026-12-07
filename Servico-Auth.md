# Serviço — Auth / Conta

## APIs

| Método / caminho | Função | Status |
| --- | --- | --- |
| `POST /api/auth/login` | Login → JWT | Pronto |
| `POST /api/auth/verificar-2fa` | 2FA | Pronto |
| `POST /api/auth/recuperar` / `redefinir` | Recuperação senha | Parcial (depende e-mail) |
| `GET /api/auth/me` | Usuário atual | Pronto |
| `/api/conta/**` | Uso / dados da conta (`ContaUsoController`) | Pronto / parcial |
| `/api/config/tokens` | Tokens API | Pronto |

## Front

| Rota | Página | Status |
| --- | --- | --- |
| `/login`, `/esqueci-senha` | Auth | Pronto |
| `/dados_conta` | `DadosConta` | Pronto |
| `/dados_usuario`, `/usuarios_sistema` | Config usuários | Parcial |
| Token API / preferências | Telas config | Pronto / parcial |

## Falta

- [ ] Recuperação de senha ponta a ponta (SMTP real)
- [ ] Políticas de senha / bloqueio avançados
- [ ] Sessões/dispositivos listáveis
