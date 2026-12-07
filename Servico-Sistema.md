# Serviço — Sistema / Config / Documentos / Fiscal

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/sistema` | `ApagarDadosController` | Pronto (perigoso; confirmação) |
| `/api/documentos` | `DocumentoErpController` | Pronto / parcial |
| `/api/auditoria` | `AuditoriaController` | Pronto |
| `/api/agenda` | `AgendaEventoController` | Pronto |
| `/api/financeiro-parametros` | Juros/multa | Pronto |
| `/api/conta` | Uso da conta | Pronto / parcial |
| `/api/config/**` | Tokens API, webhooks, parâmetros | Pronto |
| `/api/fiscal/certificado` | `FiscalCertificadoController` + service | Status A1 (path/senha em `local.properties`) |
| `/api/migracao/**` | `MigracaoCutoverController` | Reconciliar / cut-over |

### Certificado A1

Pasta `Certificado/` e senha **fora do Git**. Ver `ops/fiscal/README.md`.  
`GET /api/fiscal/certificado/status` — ambiente default `homologacao`.

## Front

| Área | Status |
| --- | --- |
| Preferências gerais / por módulo | Parcial |
| Token API / Webhooks / Config API | Pronto (bind `/api/config`) |
| Apagar dados | Pronto |
| Agenda + config agenda | Pronto / parcial |
| Auditoria | Pronto |
| Email, etiquetas, PrintNode, multiempresa | Parcial / stub |

## Falta

- [ ] Multiempresa com isolamento real
- [ ] Tokens API com escopos e rotação
- [ ] Emissão SEFAZ usando o A1 configurado
- [ ] Backup/restore pela UI (hoje: scripts/`backups/`)
