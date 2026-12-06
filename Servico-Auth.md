# Serviço — Auth / Conta

## APIs

| Método / caminho | Função | Status |
| --- | --- | --- |
| `POST /api/auth/login` | Login → JWT | Pronto |
| `POST /api/auth/register` (se exposto) | Cadastro usuário | Conforme controller |
| `GET /api/auth/me` | Usuário atual | Pronto |
| `/api/conta/**` | Uso / dados da conta (`ContaUsoController`) | Pronto / parcial |

## Front

| Rota | Página | Status |
| --- | --- | --- |
| `/login`, `/esqueci-senha` | Auth | Pronto |
| `/dados_conta` | `DadosConta` | Pronto |
| `/dados_usuario`, `/usuarios_sistema` | Config usuários | Parcial |

## Falta

- [ ] Recuperação de senha ponta a ponta (e-mail real)
- [ ] Políticas de senha / bloqueio / 2FA (se requisito)
- [ ] Sessões/dispositivos listáveis
