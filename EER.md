# EER

Modelo extraído do MySQL 8.0.45 e cruzado com as entidades JPA em `backend/src/main/java/com/temdetudo/erp/entity`.

Atualização wiki: **2026-12-06** (branch `20261206`). Backup zip: `backups/mysql/20261206/`.

`ddl-auto=none`: o schema vive no MySQL. Scripts no repositório:

| Arquivo | Função |
| --- | --- |
| `backend/src/main/resources/db/schema.sql` | Referência / bootstrap das tabelas de operação |
| `backend/src/main/resources/db/V20260829__indexes_views.sql` | FKs, índices e views |
| `backend/src/main/resources/db/V20260915__*.sql` | Midia, juros, bens, estoque auditoria |
| `backend/src/main/resources/db/V20261019__produto_origem_id.sql` | Origem produto |
| `docs/eer/schema-eer.md` | Mesmo conteúdo (no código) |

Não há arquivo `.mwb`. O diagrama Mermaid abaixo é o modelo.

## Diagrama (núcleo operacional)

```mermaid
erDiagram
    USUARIOS ||--o{ ESTOQUE_MOVIMENTACAO : registra
    USUARIOS ||--o{ INVENTARIOS : executa
    LOCAIS ||--o{ PRODUTOS : armazena
    LOCAIS ||--o{ ESTOQUE : saldo
    LOCAIS ||--o{ ESTOQUE_MOVIMENTACAO : origem_destino
    LOCAIS ||--o{ INVENTARIOS : conta
    LOCAIS ||--o{ PRODUCAO : executa
    LOCAIS ||--o{ ORDENS_SERVICO : unidade
    MARCAS ||--o{ PRODUTOS : marca
    PRODUTOS ||--o{ ESTOQUE : saldo
    PRODUTOS ||--o{ ESTOQUE_MOVIMENTACAO : move
    PRODUTOS ||--o{ INVENTARIO_ITENS : conta
    PRODUTOS ||--o{ ORDEM_COMPRA_ITENS : compra
    PRODUTOS ||--o{ NOTAS_ENTRADA_ITENS : entra
    PRODUTOS ||--o{ OS_CONSUMO : consome
    PRODUTOS ||--o{ PEDIDOS_VENDA_ITENS : vende
    INVENTARIOS ||--|{ INVENTARIO_ITENS : itens
    FORNECEDORES ||--o{ ORDENS_COMPRA : fornece
    FORNECEDORES ||--o{ NOTAS_ENTRADA : emite
    ORDENS_COMPRA ||--|{ ORDEM_COMPRA_ITENS : itens
    ORDENS_COMPRA ||--o{ NOTAS_ENTRADA : atende
    NOTAS_ENTRADA ||--|{ NOTAS_ENTRADA_ITENS : itens
    NOTAS_ENTRADA ||--o{ CONTAS_PAGAR : gera
    CLIENTES ||--o{ CONTAS_RECEBER : deve
    CLIENTES ||--o{ PEDIDOS_VENDA : compra
    CLIENTES ||--o{ ORCAMENTOS : orca
    CONTATOS ||--o{ CONTAS_PAGAR : fk_legado
    CONTATOS ||--o{ CONTAS_RECEBER : fk_legado
    CONTATOS ||--o{ ORDENS_SERVICO : fk_legado
    ORDENS_SERVICO ||--o{ OS_ITENS : itens
    ORDENS_SERVICO ||--o{ OS_CONSUMO : consumo
    ORDENS_SERVICO ||--o{ OS_HISTORICO : historico
    ORDENS_SERVICO ||--o{ OS_ARQUIVOS : arquivos
    ORDENS_SERVICO ||--o{ PRODUCAO : produz
    OS_STATUS ||--o{ ORDENS_SERVICO : status
    PEDIDOS_VENDA ||--|{ PEDIDOS_VENDA_ITENS : itens
    LOCAIS ||--o{ LOCALIZACOES : enderecos
    USUARIOS {
        int id PK
        varchar usuario UK
        varchar email UK
        enum perfil
    }
    PRODUTOS {
        int id PK
        varchar sku UK
        varchar codigo_barras UK
        varchar nome
        varchar categoria
        int marca_id FK
        int local_id FK
        bigint fornecedor_id
        decimal estoque
        decimal estoque_minimo
    }
    ESTOQUE {
        int id PK
        int produto_id FK
        int local_id FK
    }
    CLIENTES {
        int id PK
        varchar cpf_cnpj UK
        varchar nome
    }
    ORDENS_SERVICO {
        int id PK
        int numero
        int cliente_id FK
        varchar status
        int status_id FK
    }
    CONTAS_PAGAR {
        int id PK
        int fornecedor_id FK
        bigint nota_entrada_id FK
        date vencimento
        varchar status
    }
    CONTAS_RECEBER {
        int id PK
        int cliente_id FK
        date vencimento
        varchar status
    }
```

## Entidades JPA ↔ tabelas reais

| JPA | Tabela MySQL | Relacionamentos reais |
| --- | --- | --- |
| `Usuario` | `usuarios` | `perfil` é **ENUM** (`ADMIN`, `GERENTE`, `FUNCIONARIO`), não FK para `perfis` |
| `Perfil` | *(enum Java)* | Tabela `perfis` existe e **não** é usada pelo JPA |
| `Produto` | `produtos` | `categoria` é **varchar** (não FK para `categorias`); `marca_id`→`marcas`; `local_id`→`locais`; `fornecedor_id` BIGINT sem FK (tipo ≠ `fornecedores.id` INT) |
| `Categoria` | `categorias` | Cadastro isolado; produto não referencia `id` |
| `Marca` | `marcas` | `produtos.marca_id` |
| `Cliente` | `clientes` | Usado por orçamentos/pedidos; contas a receber no banco apontam a `contatos` |
| — | `fornecedores` | Sem entidade JPA; IDs nas OCs/NFs/contas |
| `EstoqueMovimentacao` | `estoque_movimentacao` | produto, locais origem/destino, usuário |
| — | `estoque` | Saldo por produto+local |
| `Inventario` / `InventarioItem` | `inventarios` / `inventario_itens` | local, usuário, produto |
| `OrdemCompra` / `OrdemCompraItem` | `ordens_compra` / `ordem_compra_itens` | Item `ordem_id` INT vs cabeçalho BIGINT — **sem FK** |
| `NotaEntrada` / `NotaEntradaItem` | `notas_entrada` / `notas_entrada_itens` | NF→OC; item.produto_id BIGINT — **sem FK** para `produtos.id` INT |
| `Caixa` | `caixa` | Sem FK; `origem` + `referencia_id` polimórficos |
| `ContaPagar` | `contas_pagar` | `fornecedor_id`→**`contatos`** (legado); `nota_entrada_id`→`notas_entrada` |
| `ContaReceber` | `contas_receber` | `cliente_id`→**`contatos`** (legado) |
| `OrdemServico` | `ordens_servico` | JPA: `numeroOS`, `cliente` string; colunas reais: `numero`, `cliente_id`, `data_abertura` |
| `OsConsumo` | `os_consumo` | `os_id`/`produto_id` BIGINT — **sem FK** |
| `Producao` | `producao` | `os_id`→`ordens_servico`; `local_id`→`locais` |
| `AgendaEvento` | `agenda_eventos` | JPA; tabela legado: `agenda` |
| — | `locais` / `localizacoes` | Sem entidade JPA; `localizacoes.local_id` BIGINT vs `locais.id` INT |
| — | `permissoes` | **Não existe** no banco nem no JPA |

## FKs no MySQL

Já existiam: `estoque`→produtos/locais; contas e OS→`contatos`; orçamentos→`clientes`; contracheques→`funcionarios`.

Incluídas em `V20260829__indexes_views.sql`: produto→marca/local; movimentação; inventário; NF→OC; contas a pagar→NF; produção; OS status/local; pedidos; agenda→usuário.

**Não alterado:** contas e OS no banco usam `contatos`; o JPA/telas usam `clientes` / `fornecedores`. Reapontar exigiria migração de dados.

## Views

| View | Função |
| --- | --- |
| `vw_produtos_estoque` | Produto + min/max + flags baixo/acima |
| `vw_estoque_baixo` | Ativos abaixo do mínimo (`minimo > 0`) |
| `vw_contas_abertas` | Pagar + receber em aberto |
| `vw_os_resumo` | OS + cliente + status + itens/consumo |
| `vw_caixa_resumo` | Totais por dia e tipo |
| `vw_producao_aberta` | Produção não finalizada |

## Índices (resumo)

Produto: SKU, código de barras, nome, categoria, ativo, fornecedor. Cadastro: uniques de categoria/marca/cliente/fornecedor. Financeiro: status+vencimento. OS: status, número, consumo. Estoque: unique produto+local.

## Satélites (tabelas no banco, sem JPA neste backend)

`anuncios`, `campanhas`, `cobrancas`, `comissoes`, `comunicados`, `contas_bancarias`, `contracheques`, `contratos`, `embalagens`, `empresas`, `entregas`, `extrato_bancario`, `funcionarios`, `metas_*`, `orcamentos`, `pedidos_venda`, `perfis`, `contatos`, `locais`, `os_itens` / `os_historico` / `os_arquivos` / `os_status`, entre outras.

## Como aplicar

Banco vazio: rode antes `schema.sql`. Depois:

```text
mysql -u USER -p temdetudo_db --default-character-set=utf8mb4 -e "source backend/src/main/resources/db/V20260829__indexes_views.sql"
```

(ajuste o caminho do `source` para o clone local.)

APIs: [[Backend]]. Telas: [[Frontend]].
