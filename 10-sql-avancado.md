# Capítulo 10 — SQL Avançado com Spring JDBC (JOINs, GROUP BY, Subqueries, CTE, Views)

## Objetivos

- Modelar um relacionamento real (Produto ↔ Categoria) e consultá-lo com JOIN.
- Usar `INNER JOIN` e `LEFT JOIN` com `ResultSetExtractor` para montar objetos aninhados.
- Usar `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`/`OFFSET`.
- Usar subqueries e CTEs (`WITH`) em consultas do Spring JDBC.
- Criar e consultar uma `VIEW` do PostgreSQL a partir do Spring JDBC.

## Pré-requisitos

- Módulos 1 a 4 completos.

## Explicação curta

Esse é o módulo em que o Spring JDBC realmente mostra sua força: como você escreve o SQL manualmente, você tem acesso a **100% dos recursos do PostgreSQL**, sem as limitações de um ORM que só sabe gerar queries dentro de um vocabulário limitado. Vamos construir e consultar um modelo relacional real.

## Prática

### Passo 1 — Modelando o relacionamento

Arquivo: `src/main/resources/db/migration/V4__criar_tabela_categoria_e_relacionamento.sql`

```sql
CREATE TABLE categoria (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL UNIQUE
);

ALTER TABLE produto
    ADD COLUMN categoria_id BIGINT REFERENCES categoria(id);

INSERT INTO categoria (nome) VALUES
    ('Periféricos'),
    ('Móveis'),
    ('Áudio e Vídeo');

UPDATE produto SET categoria_id = 1 WHERE nome IN ('Teclado Mecânico', 'Mouse Gamer');
UPDATE produto SET categoria_id = 2 WHERE nome = 'Cadeira Ergonômica';
UPDATE produto SET categoria_id = 3 WHERE nome IN ('Monitor 27 polegadas', 'Headset Bluetooth');
```

Arquivo: `src/main/java/com/cursospringjdbc/api/categoria/Categoria.java`

```java
package com.cursospringjdbc.api.categoria;

public record Categoria(Long id, String nome) {
}
```

### Passo 2 — INNER JOIN com RowMapper simples

Quando o resultado do JOIN é "achatado" (uma linha por produto, com os dados da categoria embutidos), um `RowMapper` simples já resolve:

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoComCategoria.java`

```java
package com.cursospringjdbc.api.produto;

import java.math.BigDecimal;

public record ProdutoComCategoria(
        Long id,
        String nome,
        BigDecimal preco,
        String nomeCategoria
) {
}
```

```java
public List<ProdutoComCategoria> listarComCategoria() {
    String sql = """
            SELECT p.id, p.nome, p.preco, c.nome AS nome_categoria
            FROM produto p
            INNER JOIN categoria c ON c.id = p.categoria_id
            ORDER BY p.id
            """;

    return jdbcTemplate.query(sql, (resultSet, rowNum) -> new ProdutoComCategoria(
            resultSet.getLong("id"),
            resultSet.getString("nome"),
            resultSet.getBigDecimal("preco"),
            resultSet.getString("nome_categoria")
    ));
}
```

Note o uso de **alias de coluna** (`AS nome_categoria`) para evitar ambiguidade, já que tanto `produto` quanto `categoria` têm uma coluna `nome`.

### Passo 3 — LEFT JOIN (incluindo produtos sem categoria)

`INNER JOIN` **exclui** produtos sem `categoria_id` (caso existam). Se você precisa listar **todos** os produtos, com ou sem categoria, use `LEFT JOIN`:

```java
public List<ProdutoComCategoria> listarComCategoriaOuNula() {
    String sql = """
            SELECT p.id, p.nome, p.preco, c.nome AS nome_categoria
            FROM produto p
            LEFT JOIN categoria c ON c.id = p.categoria_id
            ORDER BY p.id
            """;

    return jdbcTemplate.query(sql, (resultSet, rowNum) -> new ProdutoComCategoria(
            resultSet.getLong("id"),
            resultSet.getString("nome"),
            resultSet.getBigDecimal("preco"),
            resultSet.getString("nome_categoria") // pode vir null aqui
    ));
}
```

`resultSet.getString(...)` retorna `null` automaticamente (nunca lança exception) quando a coluna correspondente é `NULL` no banco — isso é uma característica do driver JDBC para tipos de referência como `String`. Já para tipos primitivos (como `getLong`, `getInt`), uma coluna `NULL` retorna `0`, o que pode ser perigoso — por isso, para colunas que podem ser nulas e representam números, prefira `resultSet.getObject("coluna", Long.class)`, que retorna `null` corretamente.

### Passo 4 — JOIN "um-para-muitos" com ResultSetExtractor (Categoria com sua lista de Produtos)

Esse é o caso em que um `RowMapper` simples **não é suficiente**, porque o resultado do JOIN traz uma linha por combinação categoria+produto, e precisamos **agrupar** essas linhas em uma estrutura "uma categoria, muitos produtos". Aqui usamos `ResultSetExtractor`, que vimos no Capítulo 5:

Arquivo: `src/main/java/com/cursospringjdbc/api/categoria/CategoriaComProdutos.java`

```java
package com.cursospringjdbc.api.categoria;

import com.cursospringjdbc.api.produto.Produto;

import java.util.List;

public record CategoriaComProdutos(Long id, String nome, List<Produto> produtos) {
}
```

```java
public List<CategoriaComProdutos> listarCategoriasComProdutos() {
    String sql = """
            SELECT c.id AS categoria_id, c.nome AS categoria_nome,
                   p.id AS produto_id, p.nome AS produto_nome, p.preco AS produto_preco
            FROM categoria c
            LEFT JOIN produto p ON p.categoria_id = c.id
            ORDER BY c.id, p.id
            """;

    return jdbcTemplate.query(sql, (ResultSetExtractor<List<CategoriaComProdutos>>) resultSet -> {
        Map<Long, List<Produto>> produtosPorCategoria = new LinkedHashMap<>();
        Map<Long, String> nomeDaCategoria = new LinkedHashMap<>();

        while (resultSet.next()) {
            Long categoriaId = resultSet.getLong("categoria_id");
            nomeDaCategoria.putIfAbsent(categoriaId, resultSet.getString("categoria_nome"));

            produtosPorCategoria.computeIfAbsent(categoriaId, id -> new ArrayList<>());

            Long produtoId = resultSet.getObject("produto_id", Long.class);
            if (produtoId != null) {
                Produto produto = new Produto(
                        produtoId,
                        resultSet.getString("produto_nome"),
                        resultSet.getBigDecimal("produto_preco"),
                        null,
                        null
                );
                produtosPorCategoria.get(categoriaId).add(produto);
            }
        }

        return nomeDaCategoria.entrySet().stream()
                .map(entry -> new CategoriaComProdutos(
                        entry.getKey(),
                        entry.getValue(),
                        produtosPorCategoria.get(entry.getKey())
                ))
                .toList();
    });
}
```

Usamos `LinkedHashMap` para preservar a ordem de inserção (a ordem em que as categorias aparecem no `ResultSet`, garantida pelo `ORDER BY c.id`). Esse padrão — agrupar linhas de um JOIN um-para-muitos usando um `Map` dentro de um `ResultSetExtractor` — é um dos usos mais importantes e mais comuns do Spring JDBC em projetos profissionais que não usam JPA/Hibernate (que resolveria isso automaticamente via `@OneToMany`, mas com o custo de menos controle e possíveis problemas de N+1, que veremos no Módulo 9).

### Passo 5 — GROUP BY, HAVING, ORDER BY, LIMIT/OFFSET

```java
public record ResumoCategoria(String nomeCategoria, long totalProdutos, BigDecimal precoMedio) {}

public List<ResumoCategoria> resumoPorCategoria() {
    String sql = """
            SELECT c.nome AS nome_categoria,
                   COUNT(p.id) AS total_produtos,
                   AVG(p.preco) AS preco_medio
            FROM categoria c
            LEFT JOIN produto p ON p.categoria_id = c.id
            GROUP BY c.nome
            HAVING COUNT(p.id) > 0
            ORDER BY preco_medio DESC
            """;

    return jdbcTemplate.query(sql, (resultSet, rowNum) -> new ResumoCategoria(
            resultSet.getString("nome_categoria"),
            resultSet.getLong("total_produtos"),
            resultSet.getBigDecimal("preco_medio")
    ));
}

public List<Produto> listarPaginado(int pagina, int tamanho) {
    String sql = """
            SELECT id, nome, preco, criado_em, status
            FROM produto
            ORDER BY id
            LIMIT ? OFFSET ?
            """;

    int offset = pagina * tamanho;
    return jdbcTemplate.query(sql, produtoRowMapper, tamanho, offset);
}
```

`HAVING` filtra **grupos** (depois do `GROUP BY`), diferente de `WHERE`, que filtra **linhas individuais** antes do agrupamento — aqui, `HAVING COUNT(p.id) > 0` exclui categorias sem nenhum produto associado do resumo.

### Passo 6 — Subquery

```java
public List<Produto> listarProdutosAcimaDaMedia() {
    String sql = """
            SELECT id, nome, preco, criado_em, status
            FROM produto
            WHERE preco > (SELECT AVG(preco) FROM produto)
            ORDER BY preco DESC
            """;

    return jdbcTemplate.query(sql, produtoRowMapper);
}
```

A subquery `(SELECT AVG(preco) FROM produto)` é resolvida **inteiramente pelo PostgreSQL**, em uma única ida ao banco — muito mais eficiente do que buscar a média em uma consulta separada e depois filtrar em Java.

### Passo 7 — CTE (Common Table Expression, `WITH`)

CTEs tornam queries complexas muito mais legíveis, quebrando-as em "passos nomeados":

```java
public List<ResumoCategoria> resumoPorCategoriaComCte() {
    String sql = """
            WITH produtos_por_categoria AS (
                SELECT categoria_id, COUNT(*) AS total, AVG(preco) AS media
                FROM produto
                WHERE categoria_id IS NOT NULL
                GROUP BY categoria_id
            )
            SELECT c.nome AS nome_categoria, ppc.total AS total_produtos, ppc.media AS preco_medio
            FROM produtos_por_categoria ppc
            INNER JOIN categoria c ON c.id = ppc.categoria_id
            ORDER BY ppc.media DESC
            """;

    return jdbcTemplate.query(sql, (resultSet, rowNum) -> new ResumoCategoria(
            resultSet.getString("nome_categoria"),
            resultSet.getLong("total_produtos"),
            resultSet.getBigDecimal("preco_medio")
    ));
}
```

O bloco `WITH produtos_por_categoria AS (...)` cria uma "tabela temporária nomeada", válida apenas durante a execução dessa query — o restante do SQL a consulta como se fosse uma tabela normal. Do ponto de vista do Spring JDBC, uma CTE é **apenas texto SQL**: não exige nenhuma API especial, você só escreve o SQL e chama `query()` normalmente.

### Passo 8 — VIEW consultada via Spring JDBC

Views são úteis para encapsular uma consulta complexa e reutilizá-la como se fosse uma tabela. Vamos criar uma:

Arquivo: `src/main/resources/db/migration/V5__criar_view_resumo_categoria.sql`

```sql
CREATE VIEW vw_resumo_categoria AS
SELECT c.id AS categoria_id,
       c.nome AS nome_categoria,
       COUNT(p.id) AS total_produtos,
       COALESCE(AVG(p.preco), 0) AS preco_medio
FROM categoria c
LEFT JOIN produto p ON p.categoria_id = c.id
GROUP BY c.id, c.nome;
```

E consultamos essa view **exatamente como uma tabela normal**:

```java
public List<ResumoCategoria> resumoViaView() {
    String sql = "SELECT nome_categoria, total_produtos, preco_medio FROM vw_resumo_categoria ORDER BY preco_medio DESC";

    return jdbcTemplate.query(sql, (resultSet, rowNum) -> new ResumoCategoria(
            resultSet.getString("nome_categoria"),
            resultSet.getLong("total_produtos"),
            resultSet.getBigDecimal("preco_medio")
    ));
}
```

Para o Spring JDBC, uma `VIEW` é indistinguível de uma tabela — o benefício é organizacional: a lógica de agregação fica centralizada no banco, versionada via migration, e pode ser reutilizada por múltiplas queries ou até por ferramentas de BI externas.

## Resumo do capítulo

- Spring JDBC dá acesso irrestrito a todos os recursos SQL do PostgreSQL: JOINs, agregações, subqueries, CTEs e views.
- `INNER JOIN`/`LEFT JOIN` com resultado "achatado" (uma linha por combinação) usam `RowMapper` simples.
- JOINs "um-para-muitos" (uma linha pai, várias linhas filhas) exigem agrupamento manual, tipicamente com `ResultSetExtractor` + `Map`.
- `GROUP BY`/`HAVING` para agregações, `LIMIT`/`OFFSET` para paginação simples.
- Subqueries e CTEs deixam o banco fazer o trabalho pesado, evitando processamento desnecessário em Java.
- Views encapsulam lógica complexa e são consultadas exatamente como tabelas.

## Exercícios

1. Escreva uma consulta que traga, para cada categoria, o produto **mais caro** dela (dica: pesquise `DISTINCT ON`, um recurso específico do PostgreSQL, ou use uma subquery correlacionada).
2. Reescreva `resumoPorCategoria()` usando uma subquery no `SELECT` em vez de `GROUP BY`/`HAVING`, e compare a legibilidade.
3. Adicione um filtro por categoria ao método `listarComCategoria()`, aceitando um `categoriaId` opcional (quando nulo, retorna todos).
4. Explique, com suas palavras, por que `resultSet.getObject("produto_id", Long.class)` é mais seguro do que `resultSet.getLong("produto_id")` quando a coluna pode ser `NULL`.

## Desafio

Crie uma consulta com uma CTE recursiva (`WITH RECURSIVE`) para modelar uma hierarquia de categorias (categoria pai/filha) — adicione uma coluna `categoria_pai_id` na tabela `categoria` (nova migration) e escreva uma query que retorne uma categoria e todas as suas subcategorias, recursivamente. Este é um recurso avançado do PostgreSQL; pesquise a sintaxe de `WITH RECURSIVE` antes de tentar.
