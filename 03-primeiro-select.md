# Capítulo 3 — Primeiro SELECT com Spring JDBC

## Objetivos

- Injetar um `JdbcTemplate` em um componente Spring.
- Executar seu primeiro `SELECT` usando `JdbcTemplate.query()`.
- Entender como o Spring Boot **autoconfigura** o `JdbcTemplate` a partir do `DataSource`.
- Rodar o primeiro teste manual via um `CommandLineRunner`.

## Pré-requisitos

- Capítulos 1 e 2 concluídos (projeto criado, PostgreSQL rodando, tabela `produto` populada).

## Explicação curta

Quando você adiciona `spring-boot-starter-jdbc` ao classpath e existe um `DataSource` configurado (via `application.yml`), o Spring Boot **autoconfigura automaticamente** um bean do tipo `JdbcTemplate`, pronto para ser injetado em qualquer componente gerenciado pelo Spring (`@Component`, `@Service`, `@Repository` etc.).

Isso significa que você **não precisa** criar manualmente:

```java
// Você NÃO precisa fazer isso — o Spring Boot já faz por você
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
```

Basta declarar `JdbcTemplate` como dependência no construtor da sua classe, e o Spring injeta a instância já configurada.

## Prática: criando o Repository e testando o SELECT

### Passo 1 — Criar o pacote e a classe `ProdutoRepository`

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRepository.java`

```java
package com.cursospringjdbc.api.produto;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

import java.math.BigDecimal;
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
}
```

Repare que a anotação usada é `@Repository`, e não `@Component` genérico. Isso importa por dois motivos:

1. **Semântica**: deixa explícito, para quem lê o código, que essa classe acessa dados.
2. **Tradução de exceptions**: `@Repository` ativa a `PersistenceExceptionTranslationPostProcessor` do Spring, que traduz exceptions específicas de driver/banco em subclasses de `DataAccessException` (vamos explorar isso a fundo no Módulo 8).

### Passo 2 — Criar o record `Produto`

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/Produto.java`

```java
package com.cursospringjdbc.api.produto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record Produto(
        Long id,
        String nome,
        BigDecimal preco,
        LocalDateTime criadoEm
) {
}
```

Usamos um **record** do Java (disponível desde o Java 16, e totalmente maduro no Java 21) porque `Produto`, neste ponto, é apenas um portador de dados imutável — não precisamos de setters, `equals`/`hashCode`/`toString` já vêm gerados automaticamente pelo compilador.

### Passo 3 — Testando com um `CommandLineRunner`

Para confirmar que tudo funciona sem precisar ainda de um Controller REST (isso vem no Módulo 4), vamos usar um `CommandLineRunner` — uma interface do Spring Boot cujo método `run()` é executado automaticamente logo após a aplicação subir.

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRunner.java`

```java
package com.cursospringjdbc.api.produto;

import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class ProdutoRunner implements CommandLineRunner {

    private final ProdutoRepository produtoRepository;

    public ProdutoRunner(ProdutoRepository produtoRepository) {
        this.produtoRepository = produtoRepository;
    }

    @Override
    public void run(String... args) {
        System.out.println("=== Produtos cadastrados ===");
        produtoRepository.listarTodos()
                .forEach(produto -> System.out.println(produto));
    }
}
```

Rode a aplicação (`CursoSpringJdbcApiApplication`) novamente. No console, você verá:

```
=== Produtos cadastrados ===
Produto[id=1, nome=Teclado Mecânico, preco=350.00, criadoEm=2026-07-15T10:23:11.123]
Produto[id=2, nome=Mouse Gamer, preco=180.00, criadoEm=2026-07-15T10:23:11.123]
Produto[id=3, nome=Monitor 27 polegadas, preco=1450.00, criadoEm=2026-07-15T10:23:11.123]
Produto[id=4, nome=Cadeira Ergonômica, preco=2200.00, criadoEm=2026-07-15T10:23:11.123]
Produto[id=5, nome=Headset Bluetooth, preco=90.00, criadoEm=2026-07-15T10:23:11.123]
```

E, por causa do `logging.level.org.springframework.jdbc.core: DEBUG` configurado no Capítulo 2, você também verá algo como:

```
DEBUG o.s.jdbc.core.JdbcTemplate - Executing SQL query [SELECT id, nome, preco, criado_em FROM produto ORDER BY id]
```

Isso confirma exatamente qual SQL foi enviado ao banco — extremamente útil para depuração.

## Comparação rápida: JDBC puro vs Spring JDBC (SELECT)

| Aspecto | JDBC puro (Capítulo 1) | Spring JDBC (este capítulo) |
|---|---|---|
| Abrir/fechar conexão | Manual (`try-with-resources`) | Automático |
| Criar `PreparedStatement` | Manual | Automático (internamente) |
| Iterar `ResultSet` | Manual (`while (resultSet.next())`) | Automático (`query()` itera para você) |
| Mapear linha → objeto | Código espalhado | Centralizado na lambda/`RowMapper` |
| Tratamento de exception | `SQLException` genérica | `DataAccessException` (Módulo 8) |
| Linhas de código | ~20 | ~8 |

## Resumo do capítulo

- O Spring Boot autoconfigura o bean `JdbcTemplate` automaticamente a partir do `DataSource`.
- `JdbcTemplate.query(sql, rowMapper)` executa o SELECT, itera o `ResultSet` e mapeia cada linha para um objeto, tudo em uma única chamada.
- `@Repository` deve ser usado (em vez de `@Component`) em classes de acesso a dados, pois habilita tradução automática de exceptions.
- `record` é ideal para representar dados imutáveis vindos do banco.
- `CommandLineRunner` é útil para testes manuais rápidos antes de existir uma camada REST.

## Exercícios

1. Adicione um método `buscarPorId(Long id)` em `ProdutoRepository` que retorne um único `Produto` (dica: você vai precisar de `queryForObject` — não se preocupe, ele será estudado a fundo no próximo capítulo; tente pesquisar a assinatura do método por conta própria antes).
2. Modifique o SQL de `listarTodos()` para ordenar por `preco DESC` e observe a mudança na saída do `CommandLineRunner`.
3. Explique por que usamos `resultSet.getObject("criado_em", LocalDateTime.class)` em vez de `resultSet.getTimestamp("criado_em")`.
4. O que aconteceria se a tabela `produto` estivesse vazia? O `query()` lançaria uma exception ou retornaria uma lista vazia? Teste na prática (apague os dados com `DELETE FROM produto;` direto no banco, via um cliente PostgreSQL de sua preferência, e rode a aplicação novamente — depois restaure os dados rodando a migration novamente do zero com `docker compose down -v && docker compose up -d`).

## Desafio

Crie um método `contarProdutos()` em `ProdutoRepository` que retorne um `long` com o total de produtos cadastrados, **sem trazer nenhuma linha de dados** — ou seja, usando `SELECT COUNT(*) FROM produto`. Pesquise, no Javadoc do `JdbcTemplate`, qual método é mais adequado para retornar um único valor escalar (não uma lista, não um objeto de várias colunas). Vamos revisar sua solução no próximo capítulo, quando estudarmos `queryForObject()` em profundidade.
