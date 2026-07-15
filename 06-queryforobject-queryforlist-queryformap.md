# Capítulo 6 — queryForObject(), queryForList() e queryForMap()

## Objetivos

- Usar `queryForObject()` para buscar um único registro ou um valor escalar.
- Entender e tratar `EmptyResultDataAccessException`.
- Usar `queryForList()` para consultas de valor único em múltiplas linhas.
- Usar `queryForMap()` para uma única linha com múltiplas colunas, sem criar uma classe.
- Saber quando **não** usar cada um desses métodos.

## Pré-requisitos

- Capítulo 5 concluído.

## Explicação curta

Enquanto `query()` sempre retorna uma `List<T>` (mesmo que vazia), os métodos `queryForObject()`, `queryForList()` e `queryForMap()` são atalhos para casos específicos e muito comuns:

| Método | Retorno | Quando usar |
|---|---|---|
| `queryForObject(sql, RowMapper, params)` | `T` (exatamente um objeto) | Buscar exatamente **um** registro (ex: por ID) |
| `queryForObject(sql, Class, params)` | Um valor escalar (`Long`, `String`, `BigDecimal`...) | `COUNT`, `SUM`, `MAX`, buscar uma única coluna de uma única linha |
| `queryForList(sql, Class, params)` | `List<T>` de valores escalares | Buscar uma coluna de várias linhas (ex: todos os nomes) |
| `queryForMap(sql, params)` | `Map<String, Object>` de uma única linha | Prototipagem rápida, scripts, quando não vale a pena criar uma classe |

## Prática

### 1. `queryForObject()` para buscar um único registro

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRepository.java` (novo método)

```java
public Optional<Produto> buscarPorId(Long id) {
    String sql = "SELECT id, nome, preco, criado_em FROM produto WHERE id = ?";

    try {
        Produto produto = jdbcTemplate.queryForObject(sql, produtoRowMapper, id);
        return Optional.ofNullable(produto);
    } catch (EmptyResultDataAccessException e) {
        return Optional.empty();
    }
}
```

Este é um ponto **crítico** e uma das maiores pegadinhas do Spring JDBC para iniciantes: se o `SELECT` não encontrar **nenhuma** linha, `queryForObject()` **não retorna `null`** — ele lança `EmptyResultDataAccessException`. Se encontrar **mais de uma** linha, ele lança `IncorrectResultSizeDataAccessException`.

Por isso, a forma correta e idiomática em Java 21 é capturar essa exception e converter para `Optional<Produto>`, deixando o chamador decidir o que fazer quando o produto não existir (lançar uma exception de negócio, retornar `404`, etc. — veremos isso no Módulo 8).

> Vamos estudar `EmptyResultDataAccessException` e as demais subclasses de `DataAccessException` a fundo no Módulo 8. Por enquanto, basta saber: **`queryForObject()` nunca retorna `null` silenciosamente — ele lança exception quando o resultado não é exatamente uma linha.**

### 2. `queryForObject()` para valores escalares

Muito usado para `COUNT`, `SUM`, `MAX`, `MIN`, ou para buscar uma única coluna de uma única linha:

```java
public long contarProdutos() {
    String sql = "SELECT COUNT(*) FROM produto";
    Long total = jdbcTemplate.queryForObject(sql, Long.class);
    return total != null ? total : 0L;
}

public BigDecimal buscarPrecoMaisAlto() {
    String sql = "SELECT MAX(preco) FROM produto";
    return jdbcTemplate.queryForObject(sql, BigDecimal.class);
}

public String buscarNomePorId(Long id) {
    String sql = "SELECT nome FROM produto WHERE id = ?";
    return jdbcTemplate.queryForObject(sql, String.class, id);
}
```

Repare que aqui passamos a **classe** do valor esperado (`Long.class`, `BigDecimal.class`, `String.class`) em vez de um `RowMapper` — o Spring JDBC sabe converter automaticamente o valor de uma única coluna para esses tipos simples.

**Cuidado**: `SELECT COUNT(*)` nunca retorna zero linhas (mesmo que a tabela esteja vazia, ele retorna uma linha com o valor `0`), então não há risco de `EmptyResultDataAccessException` nesse caso específico. Já `SELECT MAX(preco) FROM produto` em uma tabela vazia retorna uma linha com o valor `NULL` — por isso o retorno de `buscarPrecoMaisAlto()` pode legitimamente ser `null` em Java, mesmo sem exception.

### 3. `queryForList()` para múltiplos valores escalares

```java
public List<String> listarNomesDosProdutos() {
    String sql = "SELECT nome FROM produto ORDER BY nome";
    return jdbcTemplate.queryForList(sql, String.class);
}

public List<Long> listarIdsComPrecoAcimaDe(BigDecimal precoMinimo) {
    String sql = "SELECT id FROM produto WHERE preco > ? ORDER BY id";
    return jdbcTemplate.queryForList(sql, Long.class, precoMinimo);
}
```

Isso é equivalente a usar `query()` com um `RowMapper` que só extrai uma coluna — mas `queryForList(sql, Class, params)` é mais direto e legível quando você só precisa de uma coluna simples.

### 4. `queryForMap()` para uma linha com várias colunas, sem criar classe

```java
public Map<String, Object> buscarProdutoComoMapa(Long id) {
    String sql = "SELECT id, nome, preco, criado_em FROM produto WHERE id = ?";

    try {
        return jdbcTemplate.queryForMap(sql, id);
    } catch (EmptyResultDataAccessException e) {
        return Map.of();
    }
}
```

O retorno é um `Map<String, Object>` em que as chaves são os nomes das colunas (`"id"`, `"nome"`, `"preco"`, `"criado_em"`) e os valores são objetos Java já convertidos pelo driver (Long, String, BigDecimal, Timestamp).

**Quando usar `queryForMap()`**: é útil em scripts internos, ferramentas administrativas ou protótipos rápidos, onde criar uma classe/record só para aquele uso pontual não compensa. **Não é recomendado** para código de produção de uma API pública, pois:

- Perde-se a segurança de tipos em tempo de compilação (tudo é `Object`).
- O código que consome o mapa precisa conhecer os nomes exatos das colunas como strings "mágicas", propensas a erro de digitação sem que o compilador acuse.

Para uma API REST profissional (Módulo 4 em diante), sempre prefira `RowMapper` com um `record`/classe tipada.

## Tabela comparativa final

| Situação | Método recomendado |
|---|---|
| Buscar 1 produto por ID | `queryForObject(sql, RowMapper, id)` + tratar `EmptyResultDataAccessException` |
| Contar registros | `queryForObject(sql, Long.class)` |
| Somar/Máximo/Mínimo de uma coluna | `queryForObject(sql, BigDecimal.class)` (ou o tipo correspondente) |
| Lista de produtos completos | `query(sql, RowMapper)` |
| Lista de uma única coluna (ex: só nomes) | `queryForList(sql, Class)` |
| Uma linha, várias colunas, sem criar classe (uso interno/script) | `queryForMap(sql, params)` |

## Resumo do capítulo

- `queryForObject()` é usado tanto para um único registro tipado quanto para um valor escalar — mas **lança exception** se o resultado não tiver exatamente uma linha.
- `EmptyResultDataAccessException` deve ser tratada explicitamente e convertida para `Optional` (ou para uma exception de negócio, no Módulo 8).
- `queryForList()` é o atalho ideal para uma coluna em várias linhas.
- `queryForMap()` é útil para prototipagem, mas evitado em código de produção por perder tipagem estática.

## Exercícios

1. Implemente `buscarPrecoMedio()` retornando `BigDecimal`, usando `AVG(preco)`.
2. O que acontece se você chamar `queryForObject(sql, Produto RowMapper, id)` passando um `id` que não existe, **sem** capturar `EmptyResultDataAccessException`? Rode o código e leia a stack trace completa.
3. Reescreva `listarNomesDosProdutos()` usando `query()` com um `RowMapper` manual que retorna apenas `resultSet.getString("nome")`, e compare a legibilidade com a versão usando `queryForList()`.
4. Explique por que `queryForMap()` não é recomendado para uma API REST profissional, mesmo sendo mais rápido de escrever.

## Desafio

Implemente um método `existeProdutoComNome(String nome)` que retorne um `boolean`, sem trazer nenhuma linha de dados do banco (dica: pesquise a função SQL `EXISTS`, que permite ao PostgreSQL responder apenas verdadeiro/falso sem escanear todos os dados, e combine com `queryForObject(sql, Boolean.class, nome)`). Pense sobre por que esse método é mais eficiente do que fazer `SELECT COUNT(*) ... WHERE nome = ?` e verificar se o resultado é maior que zero.
