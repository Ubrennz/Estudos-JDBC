# Capítulo 13 — Tratamento de Exceções no Spring JDBC

## Objetivos

- Entender a hierarquia de `DataAccessException`.
- Tratar `EmptyResultDataAccessException` e `DuplicateKeyException` corretamente.
- Construir um `@RestControllerAdvice` completo e profissional.
- Entender como o Spring traduz exceptions de driver/banco (`SQLException`) para exceptions tipadas.

## Pré-requisitos

- Módulos 1 a 7 completos.

## Explicação curta

No Capítulo 1, vimos que `SQLException` (JDBC puro) é genérica demais: um número de erro (`SQLState`) que varia por banco, sem hierarquia clara em Java. O Spring resolve isso através do `SQLExceptionTranslator`, que traduz `SQLException` em subclasses de `DataAccessException` — uma hierarquia rica, **independente de banco de dados**, que você pode capturar de forma específica.

Essa tradução acontece automaticamente sempre que você usa `JdbcTemplate`/`NamedParameterJdbcTemplate` (e é uma das razões pelas quais anotamos os repositórios com `@Repository`, como vimos no Capítulo 3 — essa anotação ativa o `PersistenceExceptionTranslationPostProcessor`).

## Hierarquia principal de DataAccessException

```
DataAccessException (abstrata, unchecked)
├── DataAccessResourceFailureException      → falha de conexão/recurso (banco fora do ar)
├── DataIntegrityViolationException          → violação de integridade (NOT NULL, CHECK, FK...)
│   └── DuplicateKeyException                → violação de chave única/primária
├── IncorrectResultSizeDataAccessException   → resultado com tamanho inesperado
│   └── EmptyResultDataAccessException       → esperava 1 linha, veio 0
├── BadSqlGrammarException                   → erro de sintaxe SQL
├── CannotGetJdbcConnectionException         → não conseguiu abrir conexão
├── TransientDataAccessException             → erro temporário (pode tentar de novo)
│   └── QueryTimeoutException                 → consulta excedeu o tempo limite
└── ConcurrencyFailureException              → falha de concorrência (ex: lock)
```

**Todas essas exceptions são `RuntimeException`** (unchecked) — outra decisão consciente do Spring: forçar `throws SQLException`/`try-catch` em todo método que acessa dados seria um boilerplate desnecessário, já que, na maioria dos casos, não há nada de útil a fazer no ponto exato onde o erro ocorre — o tratamento correto normalmente acontece em uma camada mais alta (Service ou um handler global).

## Prática

### 1. EmptyResultDataAccessException (revisão do Capítulo 6, agora formalizada)

```java
public Optional<Produto> buscarPorId(Long id) {
    String sql = "SELECT id, nome, preco, criado_em, status FROM produto WHERE id = ?";
    try {
        return Optional.ofNullable(jdbcTemplate.queryForObject(sql, produtoRowMapper, id));
    } catch (EmptyResultDataAccessException e) {
        return Optional.empty();
    }
}
```

### 2. DuplicateKeyException — tratando violação de unicidade

Vamos garantir, no banco, que não existam dois produtos com o mesmo nome:

Arquivo: `src/main/resources/db/migration/V7__adicionar_constraint_unica_nome_produto.sql`

```sql
ALTER TABLE produto
    ADD CONSTRAINT uk_produto_nome UNIQUE (nome);
```

Agora, ao tentar inserir um nome duplicado, o PostgreSQL rejeita a operação, e o Spring traduz isso automaticamente para `DuplicateKeyException`:

```java
public Long inserir(String nome, BigDecimal preco) {
    String sql = "INSERT INTO produto (nome, preco) VALUES (?, ?)";
    KeyHolder keyHolder = new GeneratedKeyHolder();

    try {
        jdbcTemplate.update(connection -> {
            PreparedStatement statement = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS);
            statement.setString(1, nome);
            statement.setBigDecimal(2, preco);
            return statement;
        }, keyHolder);
    } catch (DuplicateKeyException e) {
        throw new ProdutoDuplicadoException(nome);
    }

    return keyHolder.getKey().longValue();
}
```

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoDuplicadoException.java`

```java
package com.cursospringjdbc.api.produto;

public class ProdutoDuplicadoException extends RuntimeException {

    public ProdutoDuplicadoException(String nome) {
        super("Já existe um produto chamado '" + nome + "'");
    }
}
```

Repare no padrão: o `Repository` captura a exception **técnica** (`DuplicateKeyException`, ligada ao mundo de banco de dados) e a traduz para uma exception **de domínio** (`ProdutoDuplicadoException`), que não expõe nenhum detalhe de infraestrutura para as camadas superiores (`Service`, `Controller`). Isso é um princípio importante de arquitetura: a camada de domínio não deveria "saber" que existe um banco relacional por trás.

### 3. DataIntegrityViolationException — violações de CHECK e NOT NULL

```java
public int atualizarPreco(Long id, BigDecimal novoPreco) {
    String sql = "UPDATE produto SET preco = ? WHERE id = ?";

    try {
        return jdbcTemplate.update(sql, novoPreco, id);
    } catch (DataIntegrityViolationException e) {
        // A constraint "preco >= 0" (Capítulo 2) foi violada
        throw new PrecoInvalidoException(novoPreco);
    }
}
```

`DuplicateKeyException` é uma **subclasse** de `DataIntegrityViolationException` — então, se você capturar `DataIntegrityViolationException` de forma genérica, também vai capturar duplicatas de chave. Prefira capturar a subclasse mais específica (`DuplicateKeyException`) quando quiser tratar esse caso de forma diferenciada, e deixe `DataIntegrityViolationException` para os demais casos de violação de integridade.

### 4. Handler global completo e profissional

Vamos expandir o `ProdutoExceptionHandler` do Capítulo 9 para um handler central e reutilizável, cobrindo os principais tipos de erro da aplicação:

Arquivo: `src/main/java/com/cursospringjdbc/api/shared/GlobalExceptionHandler.java`

```java
package com.cursospringjdbc.api.shared;

import com.cursospringjdbc.api.pedido.EstoqueInsuficienteException;
import com.cursospringjdbc.api.produto.ProdutoDuplicadoException;
import com.cursospringjdbc.api.produto.ProdutoNaoEncontradoException;
import org.springframework.dao.DataAccessResourceFailureException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.time.LocalDateTime;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.stream.Collectors;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ProdutoNaoEncontradoException.class)
    public ResponseEntity<Map<String, Object>> tratarNaoEncontrado(ProdutoNaoEncontradoException e) {
        return construirResposta(HttpStatus.NOT_FOUND, "Recurso não encontrado", e.getMessage());
    }

    @ExceptionHandler(ProdutoDuplicadoException.class)
    public ResponseEntity<Map<String, Object>> tratarDuplicado(ProdutoDuplicadoException e) {
        return construirResposta(HttpStatus.CONFLICT, "Conflito de dados", e.getMessage());
    }

    @ExceptionHandler(EstoqueInsuficienteException.class)
    public ResponseEntity<Map<String, Object>> tratarEstoqueInsuficiente(EstoqueInsuficienteException e) {
        return construirResposta(HttpStatus.UNPROCESSABLE_ENTITY, "Estoque insuficiente", e.getMessage());
    }

    @ExceptionHandler(DataAccessResourceFailureException.class)
    public ResponseEntity<Map<String, Object>> tratarFalhaDeConexao(DataAccessResourceFailureException e) {
        // NUNCA exponha e.getMessage() aqui — pode vazar detalhes de infraestrutura (host, porta, driver)
        return construirResposta(HttpStatus.SERVICE_UNAVAILABLE, "Serviço temporariamente indisponível",
                "Não foi possível processar sua solicitação no momento. Tente novamente em instantes.");
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> tratarValidacao(MethodArgumentNotValidException e) {
        Map<String, String> erros = e.getBindingResult().getFieldErrors().stream()
                .collect(Collectors.toMap(
                        fieldError -> fieldError.getField(),
                        fieldError -> fieldError.getDefaultMessage(),
                        (mensagem1, mensagem2) -> mensagem1,
                        LinkedHashMap::new
                ));

        Map<String, Object> corpo = new LinkedHashMap<>();
        corpo.put("timestamp", LocalDateTime.now().toString());
        corpo.put("status", HttpStatus.BAD_REQUEST.value());
        corpo.put("erro", "Dados inválidos");
        corpo.put("campos", erros);

        return ResponseEntity.badRequest().body(corpo);
    }

    private ResponseEntity<Map<String, Object>> construirResposta(HttpStatus status, String erro, String mensagem) {
        Map<String, Object> corpo = new LinkedHashMap<>();
        corpo.put("timestamp", LocalDateTime.now().toString());
        corpo.put("status", status.value());
        corpo.put("erro", erro);
        corpo.put("mensagem", mensagem);

        return ResponseEntity.status(status).body(corpo);
    }
}
```

Ponto de atenção crítico, marcado no código acima: ao tratar `DataAccessResourceFailureException` (falha de conexão com o banco), **nunca** exponha `e.getMessage()` diretamente na resposta HTTP — essa mensagem normalmente contém detalhes sensíveis de infraestrutura (host do banco, porta, nome do driver), que não deveriam vazar para o cliente da API. Prefira sempre uma mensagem genérica e amigável para o usuário final, registrando o detalhe técnico apenas em log (via `logger.error(...)`, tema que foge do escopo deste curso, mas essencial em produção).

### 5. Não delete o handler antigo do Capítulo 9

Se você seguiu o Capítulo 9 e criou `ProdutoExceptionHandler`, remova-o agora e substitua pelo `GlobalExceptionHandler` acima, centralizando todo o tratamento de exceptions da aplicação em um único lugar — essa é a prática recomendada: um handler global por aplicação (ou, em projetos muito grandes, um por módulo/bounded context), nunca um handler por Controller.

## Resumo do capítulo

- `DataAccessException` é a raiz de uma hierarquia rica de exceptions **unchecked**, independente do banco de dados usado.
- `EmptyResultDataAccessException` (resultado vazio) e `DuplicateKeyException` (violação de unicidade) são as mais usadas no dia a dia.
- O `Repository` deve traduzir exceptions técnicas em exceptions de domínio; o `Service` e o `Controller` não deveriam conhecer detalhes de infraestrutura.
- Um `@RestControllerAdvice` único e central trata todas as exceptions da aplicação, evitando vazamento de detalhes sensíveis (como mensagens de erro de conexão) para o cliente da API.

## Exercícios

1. Force uma violação de `CHECK (preco >= 0)` chamando `atualizarPreco()` com um valor negativo, e confirme que `PrecoInvalidoException` é lançada corretamente (você vai precisar criar essa exception).
2. Force uma `DuplicateKeyException` tentando inserir dois produtos com o mesmo nome via `POST /api/produtos`, e confirme que a API retorna `409 Conflict` com uma mensagem clara.
3. Pesquise (na documentação do Spring) o que é `SQLErrorCodeSQLExceptionTranslator` e explique, em poucas linhas, como o Spring sabe qual `DataAccessException` específica lançar para cada banco de dados diferente.
4. Explique por que expor `e.getMessage()` de uma `DataAccessResourceFailureException` diretamente ao cliente da API é uma má prática de segurança.

## Desafio

Implemente um teste de integração (com Testcontainers) que **pare o container do PostgreSQL no meio do teste** (dica: pesquise métodos do Testcontainers para parar um container já iniciado) e confirme que a aplicação lança `DataAccessResourceFailureException` (ou uma subclasse) ao tentar uma operação de banco nesse estado, e que o `GlobalExceptionHandler` responde com `503 Service Unavailable`.
