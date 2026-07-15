# Capítulo 5 — JdbcTemplate: o método query() em profundidade

## Objetivos

- Entender todas as *overloads* mais usadas de `JdbcTemplate.query()`.
- Diferenciar `RowMapper` de `RowCallbackHandler` e `ResultSetExtractor`.
- Usar `query()` com parâmetros posicionais (`?`) de forma segura contra SQL Injection.
- Saber quando usar cada variação de `query()`.

## Pré-requisitos

- Módulo 1 completo (projeto rodando, tabela `produto` populada).

## Explicação curta

`query()` é o método mais usado do `JdbcTemplate`. Ele existe em diversas *overloads*, mas todas seguem o mesmo padrão:

```
query(sql, [parâmetros], "algo que sabe transformar o ResultSet em objetos Java")
```

Esse "algo" pode ser de três tipos, cada um com um propósito diferente:

| Interface | Quando usar |
|---|---|
| `RowMapper<T>` | Você quer transformar **cada linha** em um objeto `T` e receber uma `List<T>` de volta. É o caso mais comum, disparado. |
| `RowCallbackHandler` | Você quer **processar** cada linha (ex: escrever em um arquivo, agregar em uma estrutura própria) sem necessariamente retornar uma lista de objetos. |
| `ResultSetExtractor<T>` | Você quer controle total sobre o `ResultSet` inteiro (por exemplo, para montar uma estrutura complexa, como um mapa de "pai com filhos" a partir de um JOIN — veremos isso no Módulo 5). |

Vamos estudar as três, sempre com exemplos reais usando a tabela `produto`.

## Prática

### 1. `query()` com `RowMapper` (o caso mais comum)

Já usamos essa forma no Capítulo 3, mas agora vamos ver com parâmetros:

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRepository.java` (novo método)

```java
public List<Produto> buscarPorFaixaDePreco(BigDecimal precoMinimo, BigDecimal precoMaximo) {
    String sql = """
            SELECT id, nome, preco, criado_em
            FROM produto
            WHERE preco BETWEEN ? AND ?
            ORDER BY preco
            """;

    return jdbcTemplate.query(sql, (resultSet, rowNum) -> new Produto(
            resultSet.getLong("id"),
            resultSet.getString("nome"),
            resultSet.getBigDecimal("preco"),
            resultSet.getObject("criado_em", LocalDateTime.class)
    ), precoMinimo, precoMaximo);
}
```

Pontos importantes:

- Usamos **text blocks** do Java (`"""`), disponíveis desde o Java 15, para escrever SQL multi-linha de forma legível — muito útil à medida que os SQLs crescem (Módulo 5).
- Os parâmetros `precoMinimo` e `precoMaximo` são passados **depois** do `RowMapper`, na mesma ordem dos `?` no SQL.
- Isso é **seguro contra SQL Injection**: o Spring JDBC usa `PreparedStatement` internamente, então os valores são enviados como parâmetros bindados, nunca concatenados na string SQL.

### 2. Extraindo o `RowMapper` para uma classe reutilizável

Repetir a mesma lambda de mapeamento em vários métodos é um sinal de que ela deveria virar uma classe (ou um campo) reutilizável. Vamos adiantar um pouco o que será aprofundado no Módulo 3:

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRowMapper.java`

```java
package com.cursospringjdbc.api.produto;

import org.springframework.jdbc.core.RowMapper;

import java.sql.ResultSet;
import java.sql.SQLException;
import java.time.LocalDateTime;

public class ProdutoRowMapper implements RowMapper<Produto> {

    @Override
    public Produto mapRow(ResultSet resultSet, int rowNum) throws SQLException {
        return new Produto(
                resultSet.getLong("id"),
                resultSet.getString("nome"),
                resultSet.getBigDecimal("preco"),
                resultSet.getObject("criado_em", LocalDateTime.class)
        );
    }
}
```

E o repository passa a reutilizá-lo:

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRepository.java` (versão atualizada)

```java
package com.cursospringjdbc.api.produto;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import java.math.BigDecimal;
import java.sql.PreparedStatement;
import java.sql.Statement;
import java.util.List;

@Repository
public class ProdutoRepository {

    private final JdbcTemplate jdbcTemplate;
    private final RowMapper<Produto> produtoRowMapper = new ProdutoRowMapper();

    public ProdutoRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<Produto> listarTodos() {
        String sql = "SELECT id, nome, preco, criado_em FROM produto ORDER BY id";
        return jdbcTemplate.query(sql, produtoRowMapper);
    }

    public List<Produto> buscarPorFaixaDePreco(BigDecimal precoMinimo, BigDecimal precoMaximo) {
        String sql = """
                SELECT id, nome, preco, criado_em
                FROM produto
                WHERE preco BETWEEN ? AND ?
                ORDER BY preco
                """;
        return jdbcTemplate.query(sql, produtoRowMapper, precoMinimo, precoMaximo);
    }

    public Long inserir(String nome, BigDecimal preco) {
        String sql = "INSERT INTO produto (nome, preco) VALUES (?, ?)";
        KeyHolder keyHolder = new GeneratedKeyHolder();

        jdbcTemplate.update(connection -> {
            PreparedStatement statement = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS);
            statement.setString(1, nome);
            statement.setBigDecimal(2, preco);
            return statement;
        }, keyHolder);

        return keyHolder.getKey().longValue();
    }

    public int atualizar(Long id, String nome, BigDecimal preco) {
        String sql = "UPDATE produto SET nome = ?, preco = ? WHERE id = ?";
        return jdbcTemplate.update(sql, nome, preco, id);
    }

    public int deletar(Long id) {
        String sql = "DELETE FROM produto WHERE id = ?";
        return jdbcTemplate.update(sql, id);
    }
}
```

### 3. `query()` com `RowCallbackHandler`

Use quando você precisa **processar** cada linha sem montar uma lista de objetos de retorno — por exemplo, para gerar um relatório em texto ou calcular uma agregação manualmente:

```java
public BigDecimal somarTodosOsPrecos() {
    String sql = "SELECT preco FROM produto";

    // Não podemos usar variável local não-final dentro de uma lambda,
    // por isso usamos um array de 1 posição como "container mutável"
    BigDecimal[] soma = { BigDecimal.ZERO };

    jdbcTemplate.query(sql, (resultSet) -> {
        soma[0] = soma[0].add(resultSet.getBigDecimal("preco"));
    });

    return soma[0];
}
```

Note que aqui usamos `RowCallbackHandler` (uma *functional interface* com o método `processRow(ResultSet rs)`), que **não retorna nada** — por isso precisamos acumular o resultado em uma variável externa. Esse padrão é menos comum; na prática, para somas e agregações, é quase sempre melhor deixar o **banco de dados fazer a soma** com `SELECT SUM(preco) FROM produto` e usar `queryForObject()` (próximo capítulo). Mostramos aqui apenas para você entender a interface.

### 4. `query()` com `ResultSetExtractor`

Use quando você precisa do `ResultSet` **inteiro**, por exemplo para montar uma estrutura mais complexa que uma lista simples (útil principalmente em JOINs "um-para-muitos", que veremos no Módulo 5):

```java
public Optional<Produto> buscarMaisCaro() {
    String sql = "SELECT id, nome, preco, criado_em FROM produto ORDER BY preco DESC LIMIT 1";

    return jdbcTemplate.query(sql, (ResultSetExtractor<Optional<Produto>>) resultSet -> {
        if (resultSet.next()) {
            return Optional.of(produtoRowMapper.mapRow(resultSet, 1));
        }
        return Optional.empty();
    });
}
```

Aqui, diferente do `RowMapper` (que é chamado automaticamente linha a linha pelo `JdbcTemplate`), o `ResultSetExtractor` recebe o `ResultSet` **bruto**, e é responsabilidade sua chamar `resultSet.next()`. Isso dá controle total — por exemplo, para decidir parar a iteração antes do fim, ou construir uma estrutura de dados que não é uma simples lista.

## Quando usar cada um

- **90% dos casos**: `RowMapper` — você quer uma lista de objetos.
- **Agregações simples**: prefira deixar o SQL fazer o trabalho (`SUM`, `COUNT`, `AVG`) e use `queryForObject()` (próximo capítulo), em vez de `RowCallbackHandler`.
- **Estruturas complexas vindas de um único ResultSet** (ex: agrupar produtos por categoria a partir de um JOIN): `ResultSetExtractor`.

## Resumo do capítulo

- `query()` é o método central para leitura de dados no Spring JDBC.
- `RowMapper<T>` mapeia cada linha para um objeto — o caso mais comum, e o que usaremos na maior parte do curso.
- `RowCallbackHandler` processa cada linha sem retorno automático — raramente necessário, pois agregações geralmente ficam melhores no próprio SQL.
- `ResultSetExtractor<T>` dá controle total sobre o `ResultSet` inteiro — útil para estruturas complexas (JOINs um-para-muitos, Módulo 5).
- Parâmetros passados via `?` são sempre bindados de forma segura (proteção nativa contra SQL Injection).

## Exercícios

1. Crie um método `buscarPorNomeContendo(String trecho)` que retorne produtos cujo nome contenha um trecho de texto (dica: use `LIKE` com `%` no SQL, passando o parâmetro já formatado, por exemplo `"%" + trecho + "%"`).
2. Reescreva o método `somarTodosOsPrecos()` usando `queryForObject()` com `SUM(preco)` (mesmo sem termos estudado formalmente `queryForObject()` ainda — tente pela documentação).
3. Explique, com suas palavras, a diferença entre `RowMapper` e `ResultSetExtractor` em termos de **quem controla a iteração do ResultSet**.
4. O que aconteceria se você esquecesse de chamar `resultSet.next()` dentro de um `ResultSetExtractor`? Teste e observe o comportamento.

## Desafio

Implemente um método `buscarResumoDePrecos()` que retorne um record `ResumoPrecos(BigDecimal minimo, BigDecimal maximo, BigDecimal media, long total)`, usando um **único** `SELECT` com `MIN`, `MAX`, `AVG` e `COUNT`, e um `ResultSetExtractor<ResumoPrecos>` para montar o objeto a partir da única linha retornada. Não use `queryForObject()` neste desafio — o objetivo é praticar `ResultSetExtractor` mesmo, já que ele será muito útil no Módulo 5.
