# Capítulo 7 — update(), batchUpdate() e execute()

## Objetivos

- Revisar `update()` com foco em suas diferentes *overloads*.
- Usar `batchUpdate()` para executar múltiplos `INSERT`/`UPDATE` de forma eficiente.
- Usar `execute()` para comandos DDL e outros comandos que não se encaixam em `query`/`update`.
- Entender o ganho de performance do `batchUpdate()` na prática, com números.

## Pré-requisitos

- Capítulos 5 e 6 concluídos.

## Explicação curta

Já usamos `update()` nos capítulos anteriores para `INSERT`, `UPDATE` e `DELETE` individuais. Neste capítulo vamos:

1. Consolidar as *overloads* de `update()`.
2. Introduzir `batchUpdate()`, que envia **vários comandos SQL em um único round-trip de rede** com o banco — uma otimização essencial quando você precisa inserir/atualizar muitos registros de uma vez (voltaremos a isso com profundidade no Módulo 9 — Performance).
3. Introduzir `execute()`, usado para comandos que não retornam contagem de linhas nem `ResultSet`, como `CREATE TABLE`, `DROP TABLE`, ou para executar SQL arbitrário via callback.

## Prática

### 1. Revisão das overloads de `update()`

```java
// (a) SQL simples, sem parâmetros
jdbcTemplate.update("DELETE FROM produto WHERE preco = 0");

// (b) SQL com parâmetros posicionais (a forma mais usada)
jdbcTemplate.update("UPDATE produto SET preco = ? WHERE id = ?", novoPreco, id);

// (c) Com PreparedStatementCreator + KeyHolder (para recuperar chave gerada — Capítulo 4)
jdbcTemplate.update(connection -> {
    PreparedStatement statement = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS);
    statement.setString(1, nome);
    return statement;
}, keyHolder);
```

### 2. `batchUpdate()` — inserindo muitos registros de forma eficiente

Imagine que você precisa importar 1000 produtos de um arquivo CSV. Fazer isso chamando `inserir()` (do Capítulo 4) mil vezes significa mil idas e voltas de rede entre a aplicação e o PostgreSQL — extremamente lento. O `batchUpdate()` agrupa todos os comandos e os envia em lotes, reduzindo drasticamente o número de round-trips.

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRepository.java` (novo método)

```java
public int[] inserirEmLote(List<Produto> produtos) {
    String sql = "INSERT INTO produto (nome, preco) VALUES (?, ?)";

    return jdbcTemplate.batchUpdate(sql, new BatchPreparedStatementSetter() {

        @Override
        public void setValues(PreparedStatement statement, int i) throws SQLException {
            Produto produto = produtos.get(i);
            statement.setString(1, produto.nome());
            statement.setBigDecimal(2, produto.preco());
        }

        @Override
        public int getBatchSize() {
            return produtos.size();
        }
    });
}
```

O retorno é um `int[]`, onde cada posição corresponde ao número de linhas afetadas por **cada comando individual** do lote (normalmente `1` para cada `INSERT` bem-sucedido).

### 3. Comparando performance: loop vs batchUpdate

Vamos provar, na prática, por que isso importa. Adicione um teste manual no `CommandLineRunner`:

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRunner.java`

```java
package com.cursospringjdbc.api.produto;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Component
public class ProdutoRunner implements CommandLineRunner {

    private final ProdutoRepository produtoRepository;

    public ProdutoRunner(ProdutoRepository produtoRepository) {
        this.produtoRepository = produtoRepository;
    }

    @Override
    public void run(String... args) {
        List<Produto> produtosDeTeste = new ArrayList<>();
        for (int i = 0; i < 500; i++) {
            produtosDeTeste.add(new Produto(null, "Produto Teste " + i, new BigDecimal("10.00"), LocalDateTime.now()));
        }

        long inicioLote = System.currentTimeMillis();
        produtoRepository.inserirEmLote(produtosDeTeste);
        long fimLote = System.currentTimeMillis();

        System.out.printf("batchUpdate: %d produtos inseridos em %d ms%n",
                produtosDeTeste.size(), (fimLote - inicioLote));
    }
}
```

Ao rodar, você verá algo como `batchUpdate: 500 produtos inseridos em 45 ms`. Se você tentar reproduzir o mesmo teste chamando `inserir()` (do Capítulo 4) dentro de um loop simples, medindo o tempo da mesma forma, o resultado tende a ser **significativamente mais lento** — a diferença cresce ainda mais à medida que o volume de dados aumenta e a latência de rede até o banco é maior (por exemplo, banco em nuvem, em vez de `localhost`).

> Vamos aprofundar esse comparativo com números mais precisos, e discutir o tamanho ideal de lote (*batch size*), no Módulo 9 — Performance.

### 4. `execute()` — comandos DDL e SQL arbitrário

`execute()` é usado quando o comando não se encaixa nem em `query()` (não retorna dados para mapear) nem em `update()` (não é um `INSERT`/`UPDATE`/`DELETE` com contagem de linhas relevante) — o exemplo clássico é DDL (`CREATE TABLE`, `DROP TABLE`, `CREATE INDEX`):

```java
public void criarTabelaTemporariaDeRelatorio() {
    String sql = """
            CREATE TEMPORARY TABLE relatorio_temp (
                produto_id BIGINT,
                nome VARCHAR(150),
                preco NUMERIC(10,2)
            )
            """;

    jdbcTemplate.execute(sql);
}
```

Em um projeto real, comandos DDL como esse normalmente ficam em **migrations do Flyway** (Capítulo 2), não espalhados pelo código Java — usamos `execute()` aqui apenas para casos pontuais, como tabelas temporárias de relatório ou scripts administrativos.

`execute()` também tem uma *overload* mais avançada, que recebe um `ConnectionCallback` ou `StatementCallback`, dando acesso direto à `Connection`/`Statement` para cenários muito específicos que fogem do padrão — não é comum precisar disso no dia a dia.

## Resumo do capítulo

- `update()` tem *overloads* para SQL simples, SQL com parâmetros e para recuperação de chave gerada.
- `batchUpdate()` agrupa múltiplos comandos em lotes, reduzindo drasticamente o número de round-trips de rede — essencial para importações e inserções em massa.
- `execute()` é usado para DDL e comandos que não se encaixam em `query`/`update` — mas, em produção, DDL deve normalmente viver em migrations do Flyway, não no código Java.

## Exercícios

1. Implemente `atualizarPrecosEmLote(Map<Long, BigDecimal> precosPorId)` usando `batchUpdate()` para atualizar o preço de vários produtos de uma vez.
2. Meça o tempo de inserção de 2000 produtos usando `batchUpdate()` e compare (documentando os números observados) com uma hipotética inserção um a um.
3. Explique, com suas palavras, por que comandos DDL geralmente não deveriam ficar espalhados em métodos Java chamados em tempo de execução.
4. `batchUpdate()` tem uma *overload* que aceita um array de `String[]` de comandos SQL distintos (não apenas o mesmo SQL repetido com parâmetros diferentes). Pesquise essa *overload* na documentação e explique quando ela seria útil.

## Desafio

Implemente `deletarEmLote(List<Long> ids)` usando `batchUpdate()` para deletar vários produtos por ID de uma só vez. Depois, pense e escreva (sem implementar ainda) como você faria a **mesma operação** usando um único `DELETE FROM produto WHERE id IN (...)` — vamos comparar as duas abordagens em termos de performance e simplicidade quando estudarmos consultas com `IN` no Módulo 6 (NamedParameterJdbcTemplate), que resolve de forma muito mais elegante o problema de passar uma lista de valores para uma cláusula `IN`.
