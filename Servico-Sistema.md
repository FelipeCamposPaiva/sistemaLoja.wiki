# Serviço — Sistema / Config / Documentos

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/sistema` | `ApagarDadosController` | Pronto (perigoso; confirmação) |
| `/api/documentos` | `DocumentoErpController` | Pronto / parcial |
| `/api/auditoria` | `AuditoriaController` | Pronto |
| `/api/agenda` | `AgendaEventoController` | Pronto |
| `/api/financeiro-parametros` | Juros/multa | Pronto |
| `/api/conta` | Uso da conta | Pronto / parcial |

## Front

| Área | Status |
| --- | --- |
| Preferências gerais / por módulo | Parcial |
| Apagar dados | Pronto |
| Agenda + config agenda | Pronto / parcial |
| Auditoria | Pronto |
| Email, etiquetas, PrintNode, webhooks, multiempresa, tokens API | Parcial / stub |

## Falta

- [ ] Multiempresa com isolamento real de dados
- [ ] Tokens API com escopos e rotação
- [ ] Backup/restore pela UI (hoje: scripts/`backups/`)
