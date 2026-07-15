# Capítulo 11 — NamedParameterJdbcTemplate

## Objetivos

- Entender a limitação dos parâmetros posicionais (`?`) do `JdbcTemplate`.
- Usar `NamedParameterJdbcTemplate` com parâmetros nomeados (`:nome`).
- Resolver o problema de cláusulas `IN` com listas de tamanho variável.
- Usar `MapSqlParameterSource` e `BeanPropertySqlParameterSource`.
- Comparar `JdbcTemplate` e `NamedParameterJdbcTemplate` lado a lado.

## Pré-requisitos

- Módulos 1 a 5 completos.

## Explicação curta

Até agora, usamos parâmetros **posicionais**: cada `?` no SQL corresponde, na ordem, a um argumento passado depois do SQL. Isso funciona bem para queries simples, mas se torna frágil à medida que a query cresce:

```java
// Query com 6 parâmetros posicionais — fácil trocar a ordem por engano
String sql = "UPDATE produto SET nome = ?, preco = ?, status = ? WHERE id = ? AND categoria_id = ? AND preco > ?";
jdbcTemplate.update(sql, nome, preco, status, id, categoriaId, precoMinimo);
```

Se você inverter `id` e `categoriaId` na chamada, **nada vai avisar você em tempo de compilação** — o bug só aparece em tempo de execução (ou pior, silenciosamente, gerando dados errados).

`NamedParameterJdbcTemplate` resolve isso permitindo nomear cada parâmetro:

```java
String sql = """
        UPDATE produto
        SET nome = :nome, preco = :preco, status = :status
        WHERE id = :id AND categoria_id = :categoriaId AND preco > :precoMinimo
        """;
```

Muito mais legível, e a ordem dos parâmetros no `Map`/objeto de parâmetros não precisa bater com a ordem no SQL.

## Prática

### Passo 1 — Configurando o bean

Assim como `JdbcTemplate`, o Spring Boot também autoconfigura um bean `NamedParameterJdbcTemplate` automaticamente, a partir do mesmo `DataSource`. Basta injetá-lo:

```java
@Repository
public class ProdutoNamedRepository {

    private final NamedParameterJdbcTemplate namedJdbcTemplate;

    public ProdutoNamedRepository(NamedParameterJdbcTemplate namedJdbcTemplate) {
        this.namedJdbcTemplate = namedJdbcTemplate;
    }
}
```

### Passo 2 — SELECT com `MapSqlParameterSource`

```java
public List<Produto> buscarPorFaixaDePrecoNomeado(BigDecimal precoMinimo, BigDecimal precoMaximo) {
    String sql = """
            SELECT id, nome, preco, criado_em, status
            FROM produto
            WHERE preco BETWEEN :precoMinimo AND :precoMaximo
            ORDER BY preco
            """;

    MapSqlParameterSource parametros = new MapSqlParameterSource()
            .addValue("precoMinimo", precoMinimo)
            .addValue("precoMaximo", precoMaximo);

    return namedJdbcTemplate.query(sql, parametros, new ProdutoRowMapper());
}
```

`MapSqlParameterSource` é a forma mais comum de fornecer parâmetros nomeados — um "builder" fluente que encadeia `.addValue(nome, valor)`.

### Passo 3 — O problema do `IN` resolvido de vez

No Capítulo 7, deixamos em aberto o desafio de deletar vários produtos por uma lista de IDs. Com parâmetros posicionais, isso é doloroso: você precisaria gerar dinamicamente uma string com `?, ?, ?` (um `?` por elemento da lista) e depois passar os valores na ordem certa — muito propenso a erro.

`NamedParameterJdbcTemplate` resolve isso de forma elegante, aceitando uma `List` diretamente como valor do parâmetro:

```java
public List<Produto> buscarPorIds(List<Long> ids) {
    String sql = "SELECT id, nome, preco, criado_em, status FROM produto WHERE id IN (:ids)";

    MapSqlParameterSource parametros = new MapSqlParameterSource()
            .addValue("ids", ids);

    return namedJdbcTemplate.query(sql, parametros, new ProdutoRowMapper());
}

public int deletarEmLotePorIds(List<Long> ids) {
    String sql = "DELETE FROM produto WHERE id IN (:ids)";

    MapSqlParameterSource parametros = new MapSqlParameterSource()
            .addValue("ids", ids);

    return namedJdbcTemplate.update(sql, parametros);
}
```

Por baixo dos panos, o Spring expande `:ids` para a quantidade correta de `?` (um para cada elemento da lista) antes de montar o `PreparedStatement` — você nunca precisa se preocupar com isso manualmente.

### Passo 4 — `BeanPropertySqlParameterSource` (parâmetros a partir de um objeto)

Quando os nomes dos parâmetros batem com os campos/getters de um objeto (como um `record` ou DTO), você pode evitar montar o `MapSqlParameterSource` manualmente:

```java
public record FiltroProduto(BigDecimal precoMinimo, BigDecimal precoMaximo, String nomeContendo) {}

public List<Produto> buscarComFiltro(FiltroProduto filtro) {
    String sql = """
            SELECT id, nome, preco, criado_em, status
            FROM produto
            WHERE preco BETWEEN :precoMinimo AND :precoMaximo
              AND nome ILIKE :nomeContendo
            ORDER BY preco
            """;

    SqlParameterSource parametros = new BeanPropertySqlParameterSource(filtro);

    // ILIKE (PostgreSQL) faz busca case-insensitive; o '%' precisa ser adicionado no valor
    Map<String, Object> valoresAjustados = Map.of(
            "precoMinimo", filtro.precoMinimo(),
            "precoMaximo", filtro.precoMaximo(),
            "nomeContendo", "%" + filtro.nomeContendo() + "%"
    );

    return namedJdbcTemplate.query(sql, new MapSqlParameterSource(valoresAjustados), new ProdutoRowMapper());
}
```

> Neste exemplo específico, precisamos ajustar o valor de `nomeContendo` (adicionando os `%` do `ILIKE`) antes de passar ao banco, então usamos `MapSqlParameterSource` no final. `BeanPropertySqlParameterSource` funciona melhor quando os valores do objeto já estão exatamente no formato esperado pelo SQL, sem nenhuma transformação necessária.

### Passo 5 — INSERT com `NamedParameterJdbcTemplate` e chave gerada

```java
public Long inserirNomeado(String nome, BigDecimal preco) {
    String sql = "INSERT INTO produto (nome, preco) VALUES (:nome, :preco)";

    MapSqlParameterSource parametros = new MapSqlParameterSource()
            .addValue("nome", nome)
            .addValue("preco", preco);

    KeyHolder keyHolder = new GeneratedKeyHolder();
    namedJdbcTemplate.update(sql, parametros, keyHolder, new String[]{"id"});

    return keyHolder.getKey().longValue();
}
```

Repare que aqui não precisamos escrever manualmente um `PreparedStatementCreator` como fizemos no Capítulo 4 — a *overload* de `update()` do `NamedParameterJdbcTemplate` que recebe um `KeyHolder` já cuida disso, bastando informar o nome da coluna de chave gerada (`new String[]{"id"}`).

## JdbcTemplate vs NamedParameterJdbcTemplate

| Aspecto | `JdbcTemplate` (`?`) | `NamedParameterJdbcTemplate` (`:nome`) |
|---|---|---|
| Legibilidade em queries com muitos parâmetros | Baixa (fácil trocar a ordem) | Alta (nome explícito) |
| Cláusula `IN` com lista dinâmica | Trabalhoso (montar `?, ?, ?` manualmente) | Trivial (`IN (:ids)`, passando uma `List`) |
| Reutilização do mesmo parâmetro várias vezes no SQL | Precisa repetir o valor na lista de argumentos | Basta usar `:nome` várias vezes no SQL |
| Overhead | Nenhum | Mínimo (parsing do SQL para extrair os nomes) |
| Uso recomendado | Queries simples, 1-3 parâmetros | Queries com muitos parâmetros, filtros dinâmicos, listas |

Ambos coexistem no mesmo projeto sem problema — muitas equipes usam `JdbcTemplate` para operações simples (CRUD básico) e `NamedParameterJdbcTemplate` para consultas mais elaboradas (filtros de busca, relatórios).

## Resumo do capítulo

- `NamedParameterJdbcTemplate` usa parâmetros nomeados (`:nome`), eliminando o risco de trocar a ordem de parâmetros posicionais.
- Resolve de forma elegante o problema de cláusulas `IN` com listas de tamanho variável.
- `MapSqlParameterSource` é a forma mais comum e flexível de fornecer parâmetros; `BeanPropertySqlParameterSource` extrai parâmetros diretamente de um objeto.
- Ambos, `JdbcTemplate` e `NamedParameterJdbcTemplate`, coexistem no mesmo projeto, cada um com seu caso de uso ideal.

## Exercícios

1. Reescreva o método `atualizar()` do Capítulo 4 usando `NamedParameterJdbcTemplate`.
2. Implemente `buscarPorCategoriaIds(List<Long> categoriaIds)` usando a cláusula `IN` com parâmetro nomeado.
3. O que acontece se você passar uma `List` **vazia** para um parâmetro usado em `IN (:ids)`? Teste e explique o comportamento (dica: pesquise se o PostgreSQL/Spring lança algum erro nesse caso, e pense em como evitar isso na camada de `Service`).
4. Reimplemente `buscarComFiltro()` de forma que os três filtros (`precoMinimo`, `precoMaximo`, `nomeContendo`) sejam **opcionais** — se algum vier nulo, ele não deve restringir a busca (dica: você vai precisar montar o SQL dinamicamente, concatenando condições `AND` apenas para os filtros informados).

## Desafio

Implemente um `atualizarEmLotePorNome(Map<String, BigDecimal> novosPrecosPorNome)` usando `NamedParameterJdbcTemplate.batchUpdate(sql, SqlParameterSource[])`, passando um array de `MapSqlParameterSource`, um para cada atualização. Compare com o `batchUpdate()` do `JdbcTemplate` (Capítulo 7) e explique qual API você considera mais legível para esse caso, e por quê.
