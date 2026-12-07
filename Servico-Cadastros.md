# Serviço — Cadastros

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/contatos` | `ContatoController` | **Pronto (leitura)** — tabela `contatos` ingerida; query `tipo`, `q`, `limit`, `offset` |
| `/api/clientes` | `ClienteController` | Pronto (CRUD, unificação, import lote, busca tiny) |
| `/api/produtos` | `ProdutoController` + `ProdutoMidiaController` | Pronto |
| `/api/categorias` | `CategoriaController` | Pronto |
| `/api/marcas` | `MarcaController` | Pronto |
| `/api/maquinas` | `MaquinaController` | Pronto |
| `/api/publico/maquinas` | `MaquinaPublicaController` | Pronto |
| `/api/naturezas-operacao` | `NaturezaOperacaoController` | Pronto |
| `/api/anuncios` | `AnuncioController` | Parcial |
| `/api/bens-patrimoniais` | `BemPatrimonialController` | Pronto |

### Contrato `/api/contatos`

Resposta camelCase compatível com o front (`nomeFantasia`, `cpfCnpj`, `tipo` = flags `eh_cliente`/`eh_fornecedor`/…).  
`id` preferencial = `legado_cliente_id` quando existir (alinha pedidos/CR); senão `contatos.id`. Campo extra `contatoId`.

### Volumes lab

| Tabela | Qtd |
| --- | --- |
| `contatos` | 829 |
| `clientes` | 807 |
| `produtos` | 11 445 |

Pedidos usam majoritariamente `clientes.id` (`cliente_id`).

## Front

| Área | Rotas / serviços | Status |
| --- | --- | --- |
| Contatos | `/contatos` · `listarClientes` → tenta `/contatos` depois `/clientes` | Pronto (bind DB) |
| Produtos | `/produtos`, form/view, mídia, kits | Pronto |
| Serviços cadastro | `/servicos` | Pronto |
| Categorias / marcas / embalagens | rotas dedicadas | Pronto |
| Vendedores / técnicos | hash list/form | Pronto |
| Móveis / máquinas | `/moveis`, `/maquinas`, `/m/:codigo` | Pronto |
| Localizações | `/localizacoes` | Pronto |
| Relatórios cadastros | `/relatorio/cadastros` | Parcial |

`ClientesFornecedores` não inicia mais com seed de `localStorage`; grava cache local só se a lista for ≤ 2 000.

## Falta

- [ ] Escrita/CRUD em `/api/contatos` (hoje escrita segue em `/api/clientes`)
- [ ] Auditoria fina de unificação em todos os vínculos
- [ ] Relatórios com exportação padronizada
- [ ] Validação fiscal de produto (NCM/origem) alinhada à emissão SEFAZ
