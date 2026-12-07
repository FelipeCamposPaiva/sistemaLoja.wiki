# Serviço — Migração / Cut-over Tiny·Olist

## Objetivo

Substituir o SaaS Tiny/Olist pelo ERP Tem de Tudo (Spring + Apache + MySQL), com dados reconciliados.

## Artefatos

| Item | Caminho |
| --- | --- |
| Alcance / checklist | `docs/tiny-fonte/ALCANCE-MIGRACAO.md` |
| Reconciliação JSON | `docs/tiny-fonte/RECONCILIACAO.json` |
| Ondas SQL | `backend/.../db/V20261206__tiny_p0`…`p6` + `V20261206__eer_views.sql` |
| Reingestão | `ops/tiny-cutover/reingest_olist.py` + `reingest-olist.ps1` |
| Relatório ingestão | `ops/tiny-cutover/REINGESTAO-OLIST.md` |
| Reconcile CLI | `ops/tiny-cutover/reconcile.py` |
| API | `GET /api/migracao/reconciliar` (`MigracaoCutoverController`) |

Zip Olist e dumps grandes ficam **fora do Git** (`.gitignore`).

## Volumes pós-reingestão (2026-12-06)

| Entidade | Qtd |
| --- | --- |
| Contatos | 829 (≥ 822 Tiny) |
| Produtos | 11 445 |
| Pedidos | 29 815 |
| CR / CP / Caixa | 17 410 / 1 682 / 24 735 |
| Contratos serviço | **0** (planilha ausente no zip) |
| Notas fiscais | 0 |

## Front após ingestão

- Cadastros, pedidos e CR/CP leem a API (não seeds).
- Pedidos e CR usam limite/período para caber na UI.
- Deploy: `frontend/dist` → Spring `static` + Apache `htdocs/erp` (`ops/node-back/deploy.mjs`).

## Critérios “pode desligar o Tiny”

Ver checklist em `ALCANCE-MIGRACAO.md` §5. Em aberto tipicamente: SEFAZ produção, chaves LI/Shopee, 1 contrato de serviço.

## Falta

- [ ] Exportar/cadastrar o contrato de serviço ativo
- [ ] NF-e/NFC-e produção
- [ ] Sync contínuo dos canais (não só carga única)
