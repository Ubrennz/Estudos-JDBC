# Capítulo 9 — CRUD Completo: Repository, Service, Controller e DTOs

## Objetivos

- Estruturar um módulo de domínio profissional (pacotes por feature).
- Criar DTOs de entrada e saída, separados da entidade de domínio.
- Implementar a camada `Service` com regras de negócio e validações.
- Implementar o `Controller` REST com todos os endpoints do CRUD.
- Testar a API completa via `curl` e/ou ferramenta HTTP.

## Pré-requisitos

- Módulos 1, 2 e 3 completos.

## Explicação curta

Até aqui, testamos tudo via `CommandLineRunner`. A partir deste capítulo, vamos expor uma **API REST de verdade**, com a separação de responsabilidades usada profissionalmente:

```
Controller  →  recebe HTTP, valida entrada, delega para o Service, monta resposta HTTP
Service     →  regras de negócio, orquestra chamadas ao Repository, lança exceptions de domínio
Repository  →  acesso a dados via JdbcTemplate (o que já vimos nos módulos anteriores)
DTO         →  objetos de transporte (entrada/saída da API), diferentes da entidade de domínio
```

Separar DTO de entidade é uma prática essencial: a entidade `Produto` representa o **modelo de dados** (o que existe no banco); os DTOs representam **o que a API expõe** — e essas duas coisas nem sempre são idênticas (por exemplo, você pode não querer expor `criadoEm` na criação, ou querer um formato diferente na resposta).

## Prática

Vamos remover o `ProdutoRunner` (não precisamos mais dele) e construir a API REST completa.

### Passo 1 — Remover o CommandLineRunner

Delete o arquivo `ProdutoRunner.java` — ele cumpriu seu papel didático e agora vamos testar via HTTP de verdade.

### Passo 2 — DTOs de entrada e saída

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRequest.java`

```java
package com.cursospringjdbc.api.produto;

import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

import java.math.BigDecimal;

public record ProdutoRequest(

        @NotBlank(message = "O nome do produto é obrigatório")
        String nome,

        @NotNull(message = "O preço é obrigatório")
        @DecimalMin(value = "0.0", inclusive = true, message = "O preço não pode ser negativo")
        BigDecimal preco
) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoResponse.java`

```java
package com.cursospringjdbc.api.produto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record ProdutoResponse(
        Long id,
        String nome,
        BigDecimal preco,
        StatusProduto status,
        LocalDateTime criadoEm
) {
    public static ProdutoResponse a partir de(Produto produto) {
        return new ProdutoResponse(
                produto.id(),
                produto.nome(),
                produto.preco(),
                produto.status(),
                produto.criadoEm()
        );
    }
}
```

> Nota: o nome de método acima foi propositalmente escrito de forma incorreta para chamar sua atenção — **nomes de métodos em Java não podem conter espaços ou acentos**. A versão correta está no arquivo completo abaixo. Preste atenção a esse tipo de detalhe ao copiar código.

Arquivo corrigido: `src/main/java/com/cursospringjdbc/api/produto/ProdutoResponse.java`

```java
package com.cursospringjdbc.api.produto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record ProdutoResponse(
        Long id,
        String nome,
        BigDecimal preco,
        StatusProduto status,
        LocalDateTime criadoEm
) {
    public static ProdutoResponse fromDomain(Produto produto) {
        return new ProdutoResponse(
                produto.id(),
                produto.nome(),
                produto.preco(),
                produto.status(),
                produto.criadoEm()
        );
    }
}
```

### Passo 3 — Exception de domínio

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoNaoEncontradoException.java`

```java
package com.cursospringjdbc.api.produto;

public class ProdutoNaoEncontradoException extends RuntimeException {

    public ProdutoNaoEncontradoException(Long id) {
        super("Produto com id " + id + " não foi encontrado");
    }
}
```

### Passo 4 — Repository completo (consolidando o que já construímos)

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoRepository.java`

```java
package com.cursospringjdbc.api.produto;

import org.springframework.dao.EmptyResultDataAccessException;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import java.math.BigDecimal;
import java.sql.PreparedStatement;
import java.sql.Statement;
import java.util.List;
import java.util.Optional;

@Repository
public class ProdutoRepository {

    private final JdbcTemplate jdbcTemplate;
    private final RowMapper<Produto> produtoRowMapper = new ProdutoRowMapper();

    public ProdutoRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<Produto> listarTodos() {
        String sql = "SELECT id, nome, preco, criado_em, status FROM produto ORDER BY id";
        return jdbcTemplate.query(sql, produtoRowMapper);
    }

    public Optional<Produto> buscarPorId(Long id) {
        String sql = "SELECT id, nome, preco, criado_em, status FROM produto WHERE id = ?";
        try {
            return Optional.ofNullable(jdbcTemplate.queryForObject(sql, produtoRowMapper, id));
        } catch (EmptyResultDataAccessException e) {
            return Optional.empty();
        }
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

### Passo 5 — Service com regras de negócio

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoService.java`

```java
package com.cursospringjdbc.api.produto;

import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class ProdutoService {

    private final ProdutoRepository produtoRepository;

    public ProdutoService(ProdutoRepository produtoRepository) {
        this.produtoRepository = produtoRepository;
    }

    public List<ProdutoResponse> listarTodos() {
        return produtoRepository.listarTodos().stream()
                .map(ProdutoResponse::fromDomain)
                .toList();
    }

    public ProdutoResponse buscarPorId(Long id) {
        Produto produto = produtoRepository.buscarPorId(id)
                .orElseThrow(() -> new ProdutoNaoEncontradoException(id));
        return ProdutoResponse.fromDomain(produto);
    }

    public ProdutoResponse criar(ProdutoRequest request) {
        Long id = produtoRepository.inserir(request.nome(), request.preco());
        return buscarPorId(id);
    }

    public ProdutoResponse atualizar(Long id, ProdutoRequest request) {
        int linhasAfetadas = produtoRepository.atualizar(id, request.nome(), request.preco());

        if (linhasAfetadas == 0) {
            throw new ProdutoNaoEncontradoException(id);
        }

        return buscarPorId(id);
    }

    public void deletar(Long id) {
        int linhasAfetadas = produtoRepository.deletar(id);

        if (linhasAfetadas == 0) {
            throw new ProdutoNaoEncontradoException(id);
        }
    }
}
```

Repare que é o `Service` — e não o `Repository` — quem decide lançar `ProdutoNaoEncontradoException`. O `Repository` só reporta **fatos** (encontrou ou não, quantas linhas afetou); é o `Service` quem traduz esses fatos em **decisões de negócio**.

### Passo 6 — Controller REST

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoController.java`

```java
package com.cursospringjdbc.api.produto;

import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/api/produtos")
public class ProdutoController {

    private final ProdutoService produtoService;

    public ProdutoController(ProdutoService produtoService) {
        this.produtoService = produtoService;
    }

    @GetMapping
    public List<ProdutoResponse> listarTodos() {
        return produtoService.listarTodos();
    }

    @GetMapping("/{id}")
    public ProdutoResponse buscarPorId(@PathVariable Long id) {
        return produtoService.buscarPorId(id);
    }

    @PostMapping
    public ResponseEntity<ProdutoResponse> criar(@Valid @RequestBody ProdutoRequest request) {
        ProdutoResponse response = produtoService.criar(request);
        URI location = URI.create("/api/produtos/" + response.id());
        return ResponseEntity.created(location).body(response);
    }

    @PutMapping("/{id}")
    public ProdutoResponse atualizar(@PathVariable Long id, @Valid @RequestBody ProdutoRequest request) {
        return produtoService.atualizar(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable Long id) {
        produtoService.deletar(id);
    }
}
```

### Passo 7 — Tratamento global de exceptions (introdução — aprofundado no Módulo 8)

Sem isso, `ProdutoNaoEncontradoException` retornaria um genérico `500 Internal Server Error`. Vamos corrigir com um `@RestControllerAdvice`:

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/ProdutoExceptionHandler.java`

```java
package com.cursospringjdbc.api.produto;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.time.LocalDateTime;
import java.util.Map;

@RestControllerAdvice
public class ProdutoExceptionHandler {

    @ExceptionHandler(ProdutoNaoEncontradoException.class)
    public ResponseEntity<Map<String, Object>> tratarNaoEncontrado(ProdutoNaoEncontradoException e) {
        Map<String, Object> corpo = Map.of(
                "timestamp", LocalDateTime.now().toString(),
                "status", HttpStatus.NOT_FOUND.value(),
                "erro", "Produto não encontrado",
                "mensagem", e.getMessage()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(corpo);
    }
}
```

> Vamos expandir bastante esse handler no Módulo 8, cobrindo `DataAccessException`, `DuplicateKeyException` e erros de validação (`MethodArgumentNotValidException`).

### Passo 8 — Testando a API

Com a aplicação rodando (`CursoSpringJdbcApiApplication`), teste com `curl`:

```bash
# Listar todos
curl http://localhost:8080/api/produtos

# Buscar por ID
curl http://localhost:8080/api/produtos/1

# Criar
curl -X POST http://localhost:8080/api/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome": "Webcam Full HD", "preco": 250.00}'

# Atualizar
curl -X PUT http://localhost:8080/api/produtos/1 \
  -H "Content-Type: application/json" \
  -d '{"nome": "Teclado Mecânico RGB", "preco": 420.00}'

# Deletar
curl -X DELETE http://localhost:8080/api/produtos/1 -i

# Buscar produto inexistente (deve retornar 404 com corpo de erro)
curl http://localhost:8080/api/produtos/9999 -i
```

## Resumo do capítulo

- Separamos claramente as responsabilidades: `Controller` (HTTP), `Service` (regras de negócio), `Repository` (dados).
- DTOs (`ProdutoRequest`/`ProdutoResponse`) protegem a API de mudanças internas na entidade e permitem validação de entrada (`@Valid`, `@NotBlank`, `@DecimalMin`).
- Exceptions de negócio (`ProdutoNaoEncontradoException`) são lançadas no `Service`, nunca no `Repository`.
- `@RestControllerAdvice` centraliza o tratamento de exceptions, evitando `try/catch` repetido em cada método do Controller.

## Exercícios

1. Adicione um endpoint `PATCH /api/produtos/{id}/status` que receba `{"status": "INATIVO"}` e atualize apenas o status do produto.
2. Adicione validação para impedir que dois produtos tenham o mesmo nome, lançando uma exception de negócio apropriada (dica: você vai precisar de um novo método no Repository, algo como `existePorNome(String nome)`).
3. Teste o comportamento da API ao enviar um `POST` sem o campo `nome` — confirme que a validação `@NotBlank` gera um erro `400 Bad Request` (mesmo sem handler customizado ainda para esse caso — o Spring já retorna 400 por padrão para erros de validação).
4. Explique, com suas palavras, por que o `Controller` não deveria conter lógica de negócio (como decidir se um produto "pode" ser deletado).

## Desafio

Adicione paginação simples ao endpoint `GET /api/produtos`, aceitando `?pagina=0&tamanho=10` como query params, e ajuste o Repository para usar `LIMIT`/`OFFSET` no SQL. Não se preocupe em fazer isso da forma mais robusta possível ainda — vamos revisitar e aprofundar paginação de verdade (com contagem total, metadados de página etc.) no Módulo 9 — Performance.
