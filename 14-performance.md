# Capítulo 14 — Performance: Batch, Paginação, Streaming, Índices e N+1

## Objetivos

- Medir e comparar batch inserts/updates contra abordagens ingênuas (loop).
- Implementar paginação robusta, com contagem total de registros.
- Usar streaming de resultados para consultas com grandes volumes de dados.
- Entender e evitar o problema de N+1 mesmo em Spring JDBC.
- Entender o papel dos índices e como identificar consultas lentas com `EXPLAIN ANALYZE`.

## Pré-requisitos

- Módulos 1 a 8 completos.

## Explicação curta

Uma das grandes vantagens do Spring JDBC é que **você enxerga exatamente o SQL que está sendo executado** — não há uma camada de ORM escondendo consultas geradas automaticamente. Isso torna mais fácil identificar e corrigir problemas de performance, mas também exige que você mesmo aplique as boas práticas que um ORM aplicaria automaticamente (como paginação e batching).

## Prática

### 1. Batch inserts/updates — retomando o Capítulo 7 com números reais

Vamos comparar de forma justa e mensurável:

```java
@Service
public class BenchmarkService {

    private final JdbcTemplate jdbcTemplate;

    public BenchmarkService(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public long inserirUmAUm(List<Produto> produtos) {
        long inicio = System.currentTimeMillis();

        for (Produto produto : produtos) {
            jdbcTemplate.update(
                    "INSERT INTO produto (nome, preco) VALUES (?, ?)",
                    produto.nome(), produto.preco());
        }

        return System.currentTimeMillis() - inicio;
    }

    public long inserirEmBatch(List<Produto> produtos) {
        long inicio = System.currentTimeMillis();

        jdbcTemplate.batchUpdate(
                "INSERT INTO produto (nome, preco) VALUES (?, ?)",
                new BatchPreparedStatementSetter() {
                    @Override
                    public void setValues(PreparedStatement ps, int i) throws SQLException {
                        Produto produto = produtos.get(i);
                        ps.setString(1, produto.nome());
                        ps.setBigDecimal(2, produto.preco());
                    }

                    @Override
                    public int getBatchSize() {
                        return produtos.size();
                    }
                });

        return System.currentTimeMillis() - inicio;
    }
}
```

Em um teste típico com 2000 registros, contra um PostgreSQL em `localhost` (a diferença cresce muito mais em bancos remotos, com maior latência de rede):

| Abordagem | Tempo aproximado |
|---|---|
| Um a um (loop) | 1500 a 3000 ms |
| `batchUpdate()` | 100 a 300 ms |

A diferença acontece porque, na abordagem "um a um", cada `INSERT` é um **round-trip de rede** completo (enviar comando, esperar resposta). No `batchUpdate()`, o driver JDBC agrupa múltiplos comandos e os envia de uma vez, reduzindo drasticamente essa sobrecarga de rede.

**Batch size ideal**: para volumes muito grandes (dezenas de milhares de registros), não envie tudo em um único batch — divida em lotes menores (ex: 500 a 1000 registros por lote), evitando consumir memória excessiva de uma vez:

```java
public void inserirEmLotesDe(List<Produto> produtos, int tamanhoDoLote) {
    for (int i = 0; i < produtos.size(); i += tamanhoDoLote) {
        List<Produto> lote = produtos.subList(i, Math.min(i + tamanhoDoLote, produtos.size()));
        inserirEmBatch(lote);
    }
}
```

### 2. Paginação robusta (com contagem total)

No Capítulo 9, implementamos paginação simples com `LIMIT`/`OFFSET`, mas sem informar ao cliente da API quantos registros existem no total. Vamos completar isso:

```java
public record PaginaDeProdutos(List<Produto> conteudo, int pagina, int tamanho, long totalDeRegistros, int totalDePaginas) {}

public PaginaDeProdutos listarPaginado(int pagina, int tamanho) {
    String sqlConteudo = """
            SELECT id, nome, preco, criado_em, status
            FROM produto
            ORDER BY id
            LIMIT ? OFFSET ?
            """;

    String sqlContagem = "SELECT COUNT(*) FROM produto";

    int offset = pagina * tamanho;
    List<Produto> conteudo = jdbcTemplate.query(sqlConteudo, produtoRowMapper, tamanho, offset);
    Long total = jdbcTemplate.queryForObject(sqlContagem, Long.class);

    int totalDePaginas = (int) Math.ceil((double) total / tamanho);

    return new PaginaDeProdutos(conteudo, pagina, tamanho, total, totalDePaginas);
}
```

Note que fazemos **duas consultas separadas**: uma para o conteúdo da página, outra para a contagem total. Isso é intencional — tentar combinar as duas em uma única query usando *window functions* (`COUNT(*) OVER()`) é possível, mas normalmente não compensa a complexidade adicional, a menos que você tenha medido e confirmado que o custo das duas queries separadas é realmente um gargalo.

**Cuidado com OFFSET em tabelas grandes**: `OFFSET` em valores muito altos (ex: página 10.000 de uma tabela com milhões de linhas) é **ineficiente**, pois o banco ainda precisa "varrer" e descartar todas as linhas anteriores ao offset. Para esses casos, a técnica recomendada é **paginação por cursor** (*keyset pagination*), que usa o último ID visto como referência:

```java
public List<Produto> listarPaginadoPorCursor(Long ultimoIdVisto, int tamanho) {
    String sql = """
            SELECT id, nome, preco, criado_em, status
            FROM produto
            WHERE id > ?
            ORDER BY id
            LIMIT ?
            """;

    return jdbcTemplate.query(sql, produtoRowMapper, ultimoIdVisto, tamanho);
}
```

Essa forma é muito mais eficiente para tabelas grandes, pois o banco usa o índice da coluna `id` (chave primária, já indexada automaticamente) para pular diretamente para o ponto correto, sem escanear linhas descartadas.

### 3. Streaming de resultados

Para processar grandes volumes de dados **sem carregar tudo na memória de uma vez** (por exemplo, exportar toda a tabela `produto` para um arquivo), use `jdbcTemplate.query()` com um `RowCallbackHandler` combinado com o modo de streaming do driver PostgreSQL:

```java
public void exportarTodosOsProdutos(Consumer<Produto> processarProduto) {
    jdbcTemplate.setFetchSize(500); // busca em lotes de 500 linhas do cursor do banco

    String sql = "SELECT id, nome, preco, criado_em, status FROM produto ORDER BY id";

    jdbcTemplate.query(sql, (RowCallbackHandler) resultSet -> {
        Produto produto = new ProdutoRowMapper().mapRow(resultSet, 0);
        processarProduto.accept(produto);
    });
}
```

`setFetchSize(500)` instrui o driver JDBC a buscar as linhas em lotes de 500 a partir de um **cursor no banco**, em vez de trazer milhões de linhas de uma vez para a memória da aplicação. Isso é essencial para processar tabelas muito grandes (ex: exportação de relatórios, migração de dados) sem esgotar a memória da JVM.

> **Atenção**: `setFetchSize()` no `JdbcTemplate` afeta **todas** as consultas feitas por aquela instância. Para não impactar outras consultas do sistema, é comum criar um `JdbcTemplate` dedicado (com um `DataSource` compartilhado) só para operações de streaming/exportação.

### 4. O problema do N+1 (mesmo sem ORM)

O N+1 é normalmente associado a ORMs (Hibernate/JPA), mas ele também pode acontecer com Spring JDBC, se você não tomar cuidado. Veja um exemplo **ruim**:

```java
// RUIM: N+1 — uma query para listar categorias, e mais N queries (uma por categoria) para buscar os produtos
public List<CategoriaComProdutos> listarComProdutosNMaisUm() {
    List<Categoria> categorias = jdbcTemplate.query(
            "SELECT id, nome FROM categoria", categoriaRowMapper);

    return categorias.stream()
            .map(categoria -> {
                List<Produto> produtos = jdbcTemplate.query(
                        "SELECT id, nome, preco, criado_em, status FROM produto WHERE categoria_id = ?",
                        produtoRowMapper, categoria.id());
                return new CategoriaComProdutos(categoria.id(), categoria.nome(), produtos);
            })
            .toList();
}
```

Se existirem 100 categorias, esse código faz **1 + 100 = 101 consultas** ao banco — um problema de performance real, que cresce proporcionalmente ao número de categorias. A correção é exatamente o que vimos no Capítulo 10 (Módulo 5): usar **um único JOIN** com `ResultSetExtractor`, trazendo tudo em **uma única consulta**, independentemente de quantas categorias existam.

Esse é um ponto importante para deixar claro: usar Spring JDBC **não protege automaticamente** contra N+1 — a proteção vem de você, desenhando as consultas corretamente (JOINs em vez de loops de consulta).

### 5. Índices e EXPLAIN ANALYZE

Todo `WHERE`, `JOIN` ou `ORDER BY` frequente em colunas sem índice tende a forçar o PostgreSQL a fazer um *sequential scan* (varrer a tabela inteira), o que é lento em tabelas grandes. Chaves primárias (`BIGSERIAL PRIMARY KEY`) já são indexadas automaticamente, mas colunas de busca frequente (como `categoria_id`, usado em JOINs) geralmente precisam de índice explícito:

Arquivo: `src/main/resources/db/migration/V8__adicionar_indice_categoria_id.sql`

```sql
CREATE INDEX idx_produto_categoria_id ON produto(categoria_id);
```

Para confirmar o impacto de um índice, use `EXPLAIN ANALYZE` diretamente em um cliente PostgreSQL (fora do Spring JDBC — essa é uma ferramenta de diagnóstico do próprio banco):

```sql
EXPLAIN ANALYZE
SELECT * FROM produto WHERE categoria_id = 1;
```

Antes do índice, você verá `Seq Scan on produto` no plano de execução; depois de criado o índice (e com volume de dados suficiente para o otimizador do PostgreSQL escolher usá-lo), verá `Index Scan using idx_produto_categoria_id`. Em tabelas pequenas (poucas centenas de linhas, como nos nossos exemplos didáticos), o PostgreSQL pode legitimamente preferir *sequential scan* mesmo com o índice presente — o otimizador estima que, para poucas linhas, escanear tudo é mais rápido do que consultar o índice. Isso é esperado, e não um bug.

## Resumo do capítulo

- `batchUpdate()` reduz drasticamente o tempo de operações em massa, comparado a loops de `update()` individuais.
- Paginação robusta inclui contagem total; para tabelas muito grandes, prefira *keyset pagination* (cursor) em vez de `OFFSET` alto.
- Streaming com `setFetchSize()` evita carregar grandes volumes de dados inteiramente na memória.
- N+1 pode acontecer mesmo em Spring JDBC, se consultas forem feitas em loop — a solução é sempre um JOIN único.
- Índices aceleram buscas/JOINs em colunas de alta seletividade; use `EXPLAIN ANALYZE` para confirmar o plano de execução real.

## Exercícios

1. Meça, no seu ambiente, o tempo de inserir 5000 produtos um a um vs em batch, e documente os números observados.
2. Implemente a versão corrigida (com JOIN único) de `listarComProdutosNMaisUm()`, reaproveitando o que você já construiu no Capítulo 10.
3. Rode `EXPLAIN ANALYZE` em uma consulta simples (`SELECT * FROM produto WHERE preco > 100`) antes e depois de criar um índice na coluna `preco`, e compare os planos de execução.
4. Explique, com suas palavras, por que `OFFSET` alto é ineficiente em tabelas grandes, e como *keyset pagination* resolve isso.

## Desafio

Popule a tabela `produto` com 100.000 registros de teste (usando `batchUpdate()` em lotes), e compare o tempo de resposta de `listarPaginado(pagina: 9000, tamanho: 20)` (usando `OFFSET`) contra uma consulta equivalente usando *keyset pagination*. Documente a diferença de tempo observada e explique o resultado com base no que foi estudado neste capítulo.
