# Capítulo 1 — Introdução ao JDBC e ao Spring JDBC

## Objetivos

Ao final deste capítulo você será capaz de:

- Explicar o que é JDBC e qual problema ele resolve.
- Escrever uma conexão JDBC pura em Java 21, sem nenhum framework.
- Identificar os problemas práticos do JDBC puro em um projeto real.
- Entender o que é o Spring JDBC e como ele resolve esses problemas.
- Comparar, em linhas gerais, Spring JDBC, Spring Data JPA e Hibernate.

## Pré-requisitos

- Conhecimento básico de Java (classes, interfaces, exceptions, try-with-resources).
- Conhecimento básico de SQL (SELECT, INSERT, UPDATE, DELETE).
- PostgreSQL instalado localmente ou via Docker (vamos configurar no Capítulo 2).
- JDK 21 instalado.
- IntelliJ IDEA instalado.

## O que é JDBC

JDBC (**Java Database Connectivity**) é uma API padrão do Java que define um conjunto de interfaces para que aplicações Java se comuniquem com bancos de dados relacionais. Ele existe desde o Java 1.1 (1997) e é a base de **todo** acesso a banco de dados relacional em Java — inclusive o Spring Data JPA e o Hibernate usam JDBC por baixo dos panos.

O JDBC define interfaces como:

- `java.sql.Connection` — representa uma conexão com o banco.
- `java.sql.Statement` / `PreparedStatement` — representam um comando SQL a ser executado.
- `java.sql.ResultSet` — representa o resultado de uma consulta.
- `java.sql.Driver` — implementado por cada fabricante de banco (PostgreSQL, MySQL, Oracle etc.) para traduzir as chamadas JDBC em comunicação real com o banco.

Ou seja: JDBC é uma **especificação**. Quem implementa de verdade é o **driver** do banco (no nosso caso, o driver PostgreSQL, `org.postgresql:postgresql`).

## JDBC puro na prática

Antes de usarmos qualquer abstração do Spring, é fundamental entender o que o Spring está escondendo de nós. Vamos escrever um SELECT usando **apenas** `java.sql.*`, sem nenhuma dependência do Spring.

### Exemplo completo: SELECT com JDBC puro

Crie um arquivo Java simples (fora de qualquer projeto Spring, só para fins didáticos) chamado `JdbcPuroExemplo.java`:

Arquivo: `JdbcPuroExemplo.java`

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class JdbcPuroExemplo {

    private static final String URL = "jdbc:postgresql://localhost:5432/curso_spring_jdbc";
    private static final String USUARIO = "postgres";
    private static final String SENHA = "postgres";

    public static void main(String[] args) {
        String sql = "SELECT id, nome, preco FROM produto WHERE preco > ?";

        // try-with-resources garante o fechamento de Connection, PreparedStatement e ResultSet
        try (Connection conexao = DriverManager.getConnection(URL, USUARIO, SENHA);
             PreparedStatement statement = conexao.prepareStatement(sql)) {

            statement.setBigDecimal(1, new java.math.BigDecimal("100.00"));

            try (ResultSet resultSet = statement.executeQuery()) {
                while (resultSet.next()) {
                    Long id = resultSet.getLong("id");
                    String nome = resultSet.getString("nome");
                    java.math.BigDecimal preco = resultSet.getBigDecimal("preco");

                    System.out.printf("Produto: id=%d, nome=%s, preco=%s%n", id, nome, preco);
                }
            }

        } catch (SQLException e) {
            // JDBC só lança SQLException, uma exception checked genérica demais
            throw new RuntimeException("Erro ao consultar produtos", e);
        }
    }
}
```

Repare no que foi necessário fazer **manualmente**:

1. Abrir a conexão via `DriverManager`.
2. Criar o `PreparedStatement` com o SQL.
3. Definir manualmente cada parâmetro (`setBigDecimal`, `setString`, `setLong`...).
4. Executar a query.
5. Iterar o `ResultSet` linha a linha.
6. Converter manualmente cada coluna para o tipo Java correto.
7. Fechar tudo (mesmo usando try-with-resources, é preciso lembrar de colocar cada recurso).
8. Tratar `SQLException`, uma exception **checked** e genérica — ela não diz se o erro foi "violação de chave única", "conexão perdida" ou "sintaxe SQL inválida" de forma tipada.

## Problemas do JDBC puro

Ao escalar esse código para um projeto real, com dezenas de tabelas e centenas de consultas, os seguintes problemas aparecem:

**1. Código repetitivo (boilerplate)**
Toda consulta repete o mesmo padrão: abrir conexão, criar statement, executar, iterar `ResultSet`, fechar recursos. Isso é chamado de *boilerplate* — código que não agrega valor de negócio, só "cerimônia" técnica.

**2. Gerenciamento manual de recursos**
Esquecer de fechar uma `Connection` ou um `ResultSet` causa vazamento de conexões (*connection leak*), um dos bugs mais comuns e mais difíceis de diagnosticar em produção.

**3. Exceptions checked genéricas**
`SQLException` obriga todo método a declarar `throws SQLException` ou capturá-la, mesmo quando não há nada de útil a fazer com ela naquele ponto do código. Além disso, ela não diferencia os tipos de erro.

**4. Mapeamento manual de ResultSet para objetos**
Transformar um `ResultSet` em um objeto Java (`Produto`, `Cliente` etc.) exige escrever `resultSet.getX(...)` para cada campo, em todo lugar que se faz uma consulta — código duplicado e propenso a erro (esquecer uma coluna, trocar a ordem).

**5. Dificuldade de testar**
Testar código que usa `DriverManager` diretamente é difícil, pois não há como facilmente trocar a conexão real por um mock em testes unitários.

**6. Configuração de pool de conexões manual**
Em produção, você nunca abre uma conexão nova a cada requisição — usa um *pool* de conexões (como HikariCP). Gerenciar isso manualmente com JDBC puro é trabalhoso.

## O que é Spring JDBC

**Spring JDBC** é o módulo do Spring Framework (pacote `org.springframework.jdbc`) que fornece uma camada de abstração **fina** sobre o JDBC puro. A palavra-chave aqui é **fina**: diferente do Spring Data JPA/Hibernate, o Spring JDBC **não** cria um mapeamento objeto-relacional completo, **não** gerencia um contexto de persistência, **não** faz *lazy loading*. Ele apenas remove o boilerplate do JDBC puro, mantendo você no controle total do SQL.

A classe central do Spring JDBC é o `JdbcTemplate` (vamos estudá-la a fundo no Módulo 2). Ela resolve os problemas do JDBC puro assim:

| Problema do JDBC puro | Como o Spring JDBC resolve |
|---|---|
| Boilerplate de abrir/fechar conexão | `JdbcTemplate` abre e fecha tudo automaticamente |
| Gerenciamento manual de recursos | Fechamento automático, mesmo em caso de exception |
| `SQLException` genérica | Traduzida para `DataAccessException` e subclasses específicas (`DuplicateKeyException`, `EmptyResultDataAccessException` etc. — Módulo 8) |
| Mapeamento manual de ResultSet | `RowMapper` reutilizável (Módulo 3) |
| Difícil de testar | `JdbcTemplate` pode ser injetado e mockado facilmente |
| Pool de conexões manual | Integração pronta com HikariCP via `DataSource` |

### O mesmo SELECT, agora com Spring JDBC

Só para você sentir o contraste (vamos aprofundar isso no Módulo 2 e configurar o projeto completo no Capítulo 2):

Arquivo: `ProdutoRepositoryPreview.java`

```java
import org.springframework.jdbc.core.JdbcTemplate;
import java.math.BigDecimal;
import java.util.List;

public class ProdutoRepositoryPreview {

    private final JdbcTemplate jdbcTemplate;

    public ProdutoRepositoryPreview(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<Produto> buscarComPrecoMaiorQue(BigDecimal precoMinimo) {
        String sql = "SELECT id, nome, preco FROM produto WHERE preco > ?";

        return jdbcTemplate.query(sql, (resultSet, rowNum) -> new Produto(
                resultSet.getLong("id"),
                resultSet.getString("nome"),
                resultSet.getBigDecimal("preco")
        ), precoMinimo);
    }
}

record Produto(Long id, String nome, BigDecimal preco) {}
```

Note que:

- Não há `Connection`, `PreparedStatement`, `ResultSet` ou `try/catch` de `SQLException` visíveis.
- O SQL continua **100% sob seu controle** — nada de SQL gerado magicamente.
- O mapeamento de linha para objeto é feito por uma *lambda* (que é um `RowMapper`).

## Spring JDBC vs Spring Data JPA vs Hibernate

Esse curso é sobre Spring JDBC, mas é importante você entender onde ele se posiciona:

**Hibernate**
É uma implementação de **ORM** (Object-Relational Mapping). Ele mapeia classes Java inteiras para tabelas, gerencia um *contexto de persistência* (cache de primeiro nível), gera SQL automaticamente a partir de anotações (`@Entity`, `@OneToMany` etc.) e suporta *lazy loading*.

- Vantagem: produtividade altíssima para CRUDs simples, menos SQL escrito à mão.
- Desvantagem: curva de aprendizado dos detalhes internos (ex: N+1, lazy loading, dirty checking), menos controle fino sobre o SQL gerado, pode gerar queries ineficientes se mal configurado.

**Spring Data JPA**
É uma camada do Spring **sobre** o Hibernate (ou outra implementação JPA), que reduz ainda mais o boilerplate, gerando repositórios a partir de interfaces (`JpaRepository<Produto, Long>`), *query methods* derivados do nome do método, etc.

- Vantagem: produtividade extrema, muito pouco código.
- Desvantagem: "mágica" demais em alguns casos, controle indireto do SQL, pode esconder problemas de performance do desenvolvedor iniciante.

**Spring JDBC**
Não é um ORM. Não gera SQL para você. Não tem contexto de persistência nem lazy loading. Você escreve o SQL, o Spring JDBC só elimina o boilerplate de execução.

- Vantagem: controle total sobre o SQL (essencial para queries complexas, relatórios, otimizações finas), menos "mágica", mais previsível, pegada de memória menor, sem *overhead* de ORM.
- Desvantagem: você escreve mais SQL manualmente, precisa mapear objetos você mesmo (ainda que de forma simplificada com `RowMapper`).

Ao longo deste curso você vai entender **quando** cada abordagem faz sentido — e por que muitas empresas usam Spring JDBC exatamente nos pontos onde precisam de controle total sobre performance e SQL.

## Resumo do capítulo

- JDBC é a API padrão do Java para acesso a bancos relacionais; todo o resto (Hibernate, JPA, Spring JDBC) é construído sobre ela.
- JDBC puro exige gerenciamento manual de conexões, statements, result sets e exceptions — muito boilerplate.
- Spring JDBC é uma camada **fina** sobre o JDBC puro: remove boilerplate, mas mantém você no controle do SQL.
- `JdbcTemplate` é a classe central do Spring JDBC (estudada a fundo no Módulo 2).
- Spring JDBC não é um ORM: não há mapeamento automático de relacionamentos, lazy loading ou contexto de persistência como no Hibernate/JPA.

## Exercícios

1. Sem rodar o código, explique com suas próprias palavras por que `SQLException` é considerada "genérica demais".
2. Liste três recursos que precisam ser fechados manualmente no exemplo de JDBC puro deste capítulo.
3. No exemplo com `JdbcTemplate`, identifique qual parte do código corresponde a um `RowMapper` (mesmo sem termos estudado a interface formalmente ainda).
4. Explique, em uma frase, a diferença central entre Spring JDBC e Spring Data JPA.

## Desafio

Pesquise (na documentação oficial do PostgreSQL ou do driver JDBC) qual é o nome completo da classe de driver JDBC do PostgreSQL (o `Driver` que implementa `java.sql.Driver`) e explique, em poucas linhas, por que — mesmo usando Spring JDBC — esse driver ainda precisa estar no classpath do projeto.

*(Não se preocupe em responder agora com certeza absoluta — vamos usar e configurar esse driver na prática já no próximo capítulo.)*
