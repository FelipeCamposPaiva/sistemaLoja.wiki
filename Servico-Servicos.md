# Serviço — OS / Produção

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/os` | `OrdemServicoController` | Pronto |
| `/api/os-consumo` | `OsConsumoController` | Pronto |
| `/api/orcamentos` | `OrcamentoController` | Pronto |
| `/api/producao` | `ProducaoController` | Pronto |
| `/api/maquinas` | Máquinas de produção | Pronto |

## Front

| Tela | Rota | Status |
| --- | --- | --- |
| Painel produção | `/painel_ordem_servicos` | Pronto |
| Orçamentos | `/orcamentos_servicos` | Pronto |
| Ordens de serviço | `/ordem_servicos` | Pronto |
| Ordens de produção | `/ordem_producao` | Pronto |
| Relatórios / exportador / técnicos | rotas dedicadas | Pronto / parcial |
| NFS serviços | `/notas_servicos` | Parcial |
| **Contratos** | `/contratos_servicos` | **Stub** |
| **Cobranças** | `/cobrancas_servicos` | **Stub** |

## Falta

- [ ] Entidades/API de contratos e cobranças recorrentes
- [ ] NFS-e municipal/nacional
- [ ] Kanban produção 100% sincronizado com API (sem estado só local)
