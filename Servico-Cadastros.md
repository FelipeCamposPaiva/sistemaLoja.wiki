# Serviço — Cadastros

## APIs

| Prefixo | Controller | Status |
| --- | --- | --- |
| `/api/clientes` | `ClienteController` | Pronto (CRUD, unificação, busca) |
| `/api/produtos` | `ProdutoController` + `ProdutoMidiaController` | Pronto |
| `/api/categorias` | `CategoriaController` | Pronto |
| `/api/marcas` | `MarcaController` | Pronto |
| `/api/maquinas` | `MaquinaController` | Pronto |
| `/api/publico/maquinas` | `MaquinaPublicaController` | Pronto |
| `/api/naturezas-operacao` | `NaturezaOperacaoController` | Pronto |
| `/api/anuncios` | `AnuncioController` | Parcial |
| `/api/bens-patrimoniais` | `BemPatrimonialController` | Pronto |

## Front

| Área | Rotas / páginas | Status |
| --- | --- | --- |
| Contatos | `/contatos` · `ClientesFornecedores` | Pronto |
| Produtos | `/produtos`, form/view, problemas fiscais, preços anúncio | Pronto |
| Serviços cadastro | `/servicos` | Pronto |
| Categorias / marcas / embalagens | rotas dedicadas | Pronto |
| Vendedores / técnicos | hash list/form | Pronto |
| Móveis / máquinas | `/moveis`, `/maquinas`, `/m/:codigo` | Pronto |
| Localizações | `/localizacoes` | Pronto |
| Relatórios cadastros | `/relatorio/cadastros` | Parcial |

## Falta

- [ ] Auditoria fina de unificação de contatos em todos os vínculos
- [ ] Relatórios cadastro com exportação padronizada
- [ ] Validação fiscal de produto (NCM/origem) alinhada à emissão SEFAZ
