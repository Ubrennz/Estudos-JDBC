# Capítulo 4 — INSERT, UPDATE e DELETE com Spring JDBC

## Objetivos

- Executar `INSERT` com `JdbcTemplate.update()`.
- Recuperar a chave gerada automaticamente (`id`) após um `INSERT`, usando `GeneratedKeyHolder`.
- Executar `UPDATE` e `DELETE` com `JdbcTemplate.update()`.
- Entender o retorno `int` de `update()` e por que ele importa.

## Pré-requisitos

- Capítulos 1, 2 e 3 concluídos.

## Explicação curta

No JDBC puro, `INSERT`, `UPDATE` e `DELETE` são executados com `PreparedStatement.executeUpdate()`, que retorna um `int` representando o número de linhas afetadas. O Spring JDBC expõe exatamente esse mesmo conceito através do método `JdbcTemplate.update(sql, parametros...)` — o nome do método é `update()` para os três casos (INSERT, UPDATE e DELETE), pois todos eles "atualizam" o estado do banco e retornam quantidade de linhas afetadas.

A única complexidade adicional aparece quando você precisa **recuperar o ID gerado automaticamente** por um `INSERT` (no nosso caso, a coluna `id BIGSERIAL`). Para isso, usamos a classe auxiliar `GeneratedKeyHolder`.

## Prática

### Passo 1 — INSERT simples (sem recuperar o ID)

Vamos começar pelo caso mais simples, adicionando um método a `ProdutoRepository`:

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRepository.java` (adicionando métodos)

```java
package com.cursospringjdbc.api.produto;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import java.math.BigDecimal;
import java.sql.PreparedStatement;
import java.sql.Statement;
import java.time.LocalDateTime;
import java.util.List;

@Repository
public class ProdutoRepository {

    private final JdbcTemplate jdbcTemplate;

    public ProdutoRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<Produto> listarTodos() {
        String sql = "SELECT id, nome, preco, criado_em FROM produto ORDER BY id";

        return jdbcTemplate.query(sql, (resultSet, rowNum) -> new Produto(
                resultSet.getLong("id"),
                resultSet.getString("nome"),
                resultSet.getBigDecimal("preco"),
                resultSet.getObject("criado_em", LocalDateTime.class)
        ));
    }

    /**
     * INSERT simples: sabemos apenas quantas linhas foram afetadas (deve ser 1),
     * sem recuperar o ID gerado.
     */
    public int inserirSemRecuperarId(String nome, BigDecimal preco) {
        String sql = "INSERT INTO produto (nome, preco) VALUES (?, ?)";
        return jdbcTemplate.update(sql, nome, preco);
    }

    /**
     * INSERT recuperando o ID gerado automaticamente pelo banco (BIGSERIAL).
     * Esta é a forma recomendada para uso real em uma API REST,
     * pois normalmente você precisa devolver o ID do recurso recém-criado.
     */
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

Observe os dois métodos de INSERT lado a lado:

- `inserirSemRecuperarId`: usa a forma mais simples de `update(sql, parametros...)` — ideal quando você **não precisa** do ID gerado (ex: tabelas de log/auditoria).
- `inserir`: usa a *overload* de `update()` que recebe um `PreparedStatementCreator` (a lambda `connection -> {...}`) e um `KeyHolder`. É essa a forma correta quando você precisa devolver o ID recém-criado para quem chamou (por exemplo, em uma API REST que retorna `201 Created` com o recurso criado, incluindo seu ID).

Repare também que passamos explicitamente `Statement.RETURN_GENERATED_KEYS` ao criar o `PreparedStatement` — é essa flag que instrui o driver JDBC do PostgreSQL a devolver a chave gerada.

### Passo 2 — Testando no `CommandLineRunner`

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRunner.java`

```java
package com.cursospringjdbc.api.produto;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;

@Component
public class ProdutoRunner implements CommandLineRunner {

    private final ProdutoRepository produtoRepository;

    public ProdutoRunner(ProdutoRepository produtoRepository) {
        this.produtoRepository = produtoRepository;
    }

    @Override
    public void run(String... args) {
        System.out.println("=== Produtos antes do INSERT ===");
        produtoRepository.listarTodos().forEach(System.out::println);

        Long novoId = produtoRepository.inserir("Webcam Full HD", new BigDecimal("250.00"));
        System.out.println("Produto inserido com id = " + novoId);

        int linhasAtualizadas = produtoRepository.atualizar(novoId, "Webcam 4K", new BigDecimal("310.00"));
        System.out.println("Linhas atualizadas: " + linhasAtualizadas);

        System.out.println("=== Produtos depois do UPDATE ===");
        produtoRepository.listarTodos().forEach(System.out::println);

        int linhasDeletadas = produtoRepository.deletar(novoId);
        System.out.println("Linhas deletadas: " + linhasDeletadas);

        System.out.println("=== Produtos depois do DELETE ===");
        produtoRepository.listarTodos().forEach(System.out::println);
    }
}
```

Rode a aplicação e observe a saída — você verá o produto sendo inserido (com um novo `id`, provavelmente `6`), depois atualizado (nome e preço mudam) e, por fim, removido.

### Por que verificar o retorno de `update()`?

O `int` retornado por `update()` representa a quantidade de linhas afetadas. Isso é importante para **detectar situações inesperadas**:

```java
public void atualizarOuFalhar(Long id, String nome, BigDecimal preco) {
    String sql = "UPDATE produto SET nome = ?, preco = ? WHERE id = ?";
    int linhasAfetadas = jdbcTemplate.update(sql, nome, preco, id);

    if (linhasAfetadas == 0) {
        throw new ProdutoNaoEncontradoException(id);
    }
}
```

Se `id` não existir, o `UPDATE` não lança exception nenhuma — ele simplesmente afeta **zero linhas**. Ignorar o retorno de `update()` é um erro comum que leva a bugs silenciosos (a aplicação "acha" que atualizou algo, mas na verdade não fez nada).

Vamos formalizar essa exception customizada (`ProdutoNaoEncontradoException`) no Módulo 4, quando construirmos a API REST completa.

## Resumo do capítulo

- `JdbcTemplate.update(sql, parametros...)` é usado para `INSERT`, `UPDATE` e `DELETE`, retornando o número de linhas afetadas.
- Para recuperar uma chave gerada automaticamente (`BIGSERIAL`), use a *overload* de `update()` com `PreparedStatementCreator` + `KeyHolder`, e a flag `Statement.RETURN_GENERATED_KEYS`.
- Sempre verifique o retorno de `update()` para detectar `UPDATE`/`DELETE` que não afetaram nenhuma linha — isso não gera exception automaticamente.

## Exercícios

1. Modifique `inserir()` para também aceitar e persistir a coluna `criado_em` manualmente (em vez de depender do `DEFAULT NOW()` do banco), usando `LocalDateTime.now()`.
2. Escreva um método `atualizarPreco(Long id, BigDecimal novoPreco)` que atualize **apenas** a coluna `preco`, sem alterar o `nome`.
3. Escreva um teste manual no `CommandLineRunner` que tente deletar um produto com `id = 9999` (que não existe) e imprima o retorno de `deletar()`. Confirme que o retorno é `0`.
4. Explique, com suas palavras, por que `Statement.RETURN_GENERATED_KEYS` é necessário e o que aconteceria se você o omitisse.

## Desafio

Crie um método `inserirEmLote(List<Produto> produtos)` que insira vários produtos de uma vez, retornando a lista de IDs gerados. Não se preocupe em usar batch de verdade ainda (isso é assunto do Módulo 9 — Performance); a ideia aqui é apenas **repetir a chamada a `inserir()` dentro de um loop** e coletar os resultados. Vamos revisitar esse mesmo método no Módulo 9 e otimizá-lo com `batchUpdate()`, e você vai poder comparar a diferença de performance na prática.
