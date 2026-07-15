# Capítulo 16 — Projeto Final (Parte 2): Implementação Completa

## Objetivos

- Implementar todos os Repositories, Services e Controllers do sistema de biblioteca.
- Implementar as regras de negócio centrais: emprestar e devolver um exemplar.
- Implementar filtros combináveis e paginação nas listagens.
- Implementar tratamento de erros consistente em toda a aplicação.

## Pré-requisitos

- Capítulo 15 concluído (projeto criado, migrations aplicadas).

## Módulo Autor

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/autor/Autor.java`

```java
package com.cursospringjdbc.biblioteca.autor;

public record Autor(Long id, String nome, String nacionalidade) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/autor/AutorRowMapper.java`

```java
package com.cursospringjdbc.biblioteca.autor;

import org.springframework.jdbc.core.RowMapper;

import java.sql.ResultSet;
import java.sql.SQLException;

public class AutorRowMapper implements RowMapper<Autor> {

    @Override
    public Autor mapRow(ResultSet resultSet, int rowNum) throws SQLException {
        return new Autor(
                resultSet.getLong("id"),
                resultSet.getString("nome"),
                resultSet.getString("nacionalidade")
        );
    }
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/autor/AutorRepository.java`

```java
package com.cursospringjdbc.biblioteca.autor;

import org.springframework.dao.EmptyResultDataAccessException;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import java.sql.PreparedStatement;
import java.sql.Statement;
import java.util.List;
import java.util.Optional;

@Repository
public class AutorRepository {

    private final JdbcTemplate jdbcTemplate;
    private final RowMapper<Autor> autorRowMapper = new AutorRowMapper();

    public AutorRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<Autor> listarTodos() {
        return jdbcTemplate.query("SELECT id, nome, nacionalidade FROM autor ORDER BY nome", autorRowMapper);
    }

    public Optional<Autor> buscarPorId(Long id) {
        String sql = "SELECT id, nome, nacionalidade FROM autor WHERE id = ?";
        try {
            return Optional.ofNullable(jdbcTemplate.queryForObject(sql, autorRowMapper, id));
        } catch (EmptyResultDataAccessException e) {
            return Optional.empty();
        }
    }

    public Long inserir(String nome, String nacionalidade) {
        String sql = "INSERT INTO autor (nome, nacionalidade) VALUES (?, ?)";
        KeyHolder keyHolder = new GeneratedKeyHolder();

        jdbcTemplate.update(connection -> {
            PreparedStatement statement = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS);
            statement.setString(1, nome);
            statement.setString(2, nacionalidade);
            return statement;
        }, keyHolder);

        return keyHolder.getKey().longValue();
    }

    public boolean existePorId(Long id) {
        String sql = "SELECT EXISTS(SELECT 1 FROM autor WHERE id = ?)";
        return Boolean.TRUE.equals(jdbcTemplate.queryForObject(sql, Boolean.class, id));
    }
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/autor/AutorRequest.java`

```java
package com.cursospringjdbc.biblioteca.autor;

import jakarta.validation.constraints.NotBlank;

public record AutorRequest(
        @NotBlank(message = "O nome do autor é obrigatório") String nome,
        @NotBlank(message = "A nacionalidade é obrigatória") String nacionalidade
) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/autor/AutorService.java`

```java
package com.cursospringjdbc.biblioteca.autor;

import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class AutorService {

    private final AutorRepository autorRepository;

    public AutorService(AutorRepository autorRepository) {
        this.autorRepository = autorRepository;
    }

    public List<Autor> listarTodos() {
        return autorRepository.listarTodos();
    }

    public Autor buscarPorId(Long id) {
        return autorRepository.buscarPorId(id)
                .orElseThrow(() -> new AutorNaoEncontradoException(id));
    }

    public Autor criar(AutorRequest request) {
        Long id = autorRepository.inserir(request.nome(), request.nacionalidade());
        return buscarPorId(id);
    }
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/autor/AutorNaoEncontradoException.java`

```java
package com.cursospringjdbc.biblioteca.autor;

public class AutorNaoEncontradoException extends RuntimeException {
    public AutorNaoEncontradoException(Long id) {
        super("Autor com id " + id + " não foi encontrado");
    }
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/autor/AutorController.java`

```java
package com.cursospringjdbc.biblioteca.autor;

import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/api/autores")
public class AutorController {

    private final AutorService autorService;

    public AutorController(AutorService autorService) {
        this.autorService = autorService;
    }

    @GetMapping
    public List<Autor> listarTodos() {
        return autorService.listarTodos();
    }

    @GetMapping("/{id}")
    public Autor buscarPorId(@PathVariable Long id) {
        return autorService.buscarPorId(id);
    }

    @PostMapping
    public ResponseEntity<Autor> criar(@Valid @RequestBody AutorRequest request) {
        Autor autor = autorService.criar(request);
        return ResponseEntity.created(URI.create("/api/autores/" + autor.id())).body(autor);
    }
}
```

## Módulo Livro (com filtros combináveis e paginação)

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/livro/Livro.java`

```java
package com.cursospringjdbc.biblioteca.livro;

public record Livro(Long id, String titulo, String isbn, int anoPublicacao, Long autorId) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/livro/LivroComAutor.java`

```java
package com.cursospringjdbc.biblioteca.livro;

public record LivroComAutor(
        Long id, String titulo, String isbn, int anoPublicacao,
        Long autorId, String nomeAutor
) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/livro/FiltroLivro.java`

```java
package com.cursospringjdbc.biblioteca.livro;

public record FiltroLivro(String tituloContendo, Long autorId, Integer anoPublicacao) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/livro/PaginaDeLivros.java`

```java
package com.cursospringjdbc.biblioteca.livro;

import java.util.List;

public record PaginaDeLivros(List<LivroComAutor> conteudo, int pagina, int tamanho, long totalDeRegistros) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/livro/LivroRepository.java`

```java
package com.cursospringjdbc.biblioteca.livro;

import org.springframework.dao.EmptyResultDataAccessException;
import org.springframework.jdbc.core.namedparam.MapSqlParameterSource;
import org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public class LivroRepository {

    private final NamedParameterJdbcTemplate jdbcTemplate;

    public LivroRepository(NamedParameterJdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public PaginaDeLivros buscarComFiltro(FiltroLivro filtro, int pagina, int tamanho) {
        StringBuilder condicoes = new StringBuilder(" WHERE 1 = 1 ");
        MapSqlParameterSource parametros = new MapSqlParameterSource();

        if (filtro.tituloContendo() != null && !filtro.tituloContendo().isBlank()) {
            condicoes.append(" AND l.titulo ILIKE :titulo ");
            parametros.addValue("titulo", "%" + filtro.tituloContendo() + "%");
        }

        if (filtro.autorId() != null) {
            condicoes.append(" AND l.autor_id = :autorId ");
            parametros.addValue("autorId", filtro.autorId());
        }

        if (filtro.anoPublicacao() != null) {
            condicoes.append(" AND l.ano_publicacao = :ano ");
            parametros.addValue("ano", filtro.anoPublicacao());
        }

        String sqlConteudo = """
                SELECT l.id, l.titulo, l.isbn, l.ano_publicacao, l.autor_id, a.nome AS nome_autor
                FROM livro l
                INNER JOIN autor a ON a.id = l.autor_id
                """ + condicoes + """
                ORDER BY l.titulo
                LIMIT :tamanho OFFSET :offset
                """;

        String sqlContagem = "SELECT COUNT(*) FROM livro l" + condicoes;

        parametros.addValue("tamanho", tamanho);
        parametros.addValue("offset", pagina * tamanho);

        List<LivroComAutor> conteudo = jdbcTemplate.query(sqlConteudo, parametros, (resultSet, rowNum) -> new LivroComAutor(
                resultSet.getLong("id"),
                resultSet.getString("titulo"),
                resultSet.getString("isbn"),
                resultSet.getInt("ano_publicacao"),
                resultSet.getLong("autor_id"),
                resultSet.getString("nome_autor")
        ));

        Long total = jdbcTemplate.queryForObject(sqlContagem, parametros, Long.class);

        return new PaginaDeLivros(conteudo, pagina, tamanho, total != null ? total : 0L);
    }

    public Optional<Livro> buscarPorId(Long id) {
        String sql = "SELECT id, titulo, isbn, ano_publicacao, autor_id FROM livro WHERE id = :id";
        MapSqlParameterSource parametros = new MapSqlParameterSource().addValue("id", id);

        try {
            Livro livro = jdbcTemplate.queryForObject(sql, parametros, (resultSet, rowNum) -> new Livro(
                    resultSet.getLong("id"),
                    resultSet.getString("titulo"),
                    resultSet.getString("isbn"),
                    resultSet.getInt("ano_publicacao"),
                    resultSet.getLong("autor_id")
            ));
            return Optional.ofNullable(livro);
        } catch (EmptyResultDataAccessException e) {
            return Optional.empty();
        }
    }

    public Long inserir(String titulo, String isbn, int anoPublicacao, Long autorId) {
        String sql = """
                INSERT INTO livro (titulo, isbn, ano_publicacao, autor_id)
                VALUES (:titulo, :isbn, :ano, :autorId)
                """;

        MapSqlParameterSource parametros = new MapSqlParameterSource()
                .addValue("titulo", titulo)
                .addValue("isbn", isbn)
                .addValue("ano", anoPublicacao)
                .addValue("autorId", autorId);

        KeyHolder keyHolder = new GeneratedKeyHolder();
        jdbcTemplate.update(sql, parametros, keyHolder, new String[]{"id"});

        return keyHolder.getKey().longValue();
    }
}
```

Repare que este Repository usa `NamedParameterJdbcTemplate` (Módulo 6), essencial aqui porque o SQL é **montado dinamicamente** — cada filtro opcional adiciona uma condição `AND` apenas se o valor correspondente foi informado. Essa técnica (montar o `WHERE` dinamicamente a partir de filtros opcionais) é um dos casos de uso mais comuns e mais importantes do Spring JDBC em aplicações reais, e seria muito mais difícil de fazer de forma legível com parâmetros posicionais (`?`).

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/livro/LivroRequest.java`

```java
package com.cursospringjdbc.biblioteca.livro;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

public record LivroRequest(
        @NotBlank(message = "O título é obrigatório") String titulo,
        @NotBlank(message = "O ISBN é obrigatório") String isbn,
        @Min(value = 1, message = "O ano de publicação deve ser positivo") int anoPublicacao,
        @NotNull(message = "O autor é obrigatório") Long autorId
) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/livro/LivroNaoEncontradoException.java`

```java
package com.cursospringjdbc.biblioteca.livro;

public class LivroNaoEncontradoException extends RuntimeException {
    public LivroNaoEncontradoException(Long id) {
        super("Livro com id " + id + " não foi encontrado");
    }
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/livro/LivroService.java`

```java
package com.cursospringjdbc.biblioteca.livro;

import com.cursospringjdbc.biblioteca.autor.AutorRepository;
import com.cursospringjdbc.biblioteca.autor.AutorNaoEncontradoException;
import org.springframework.stereotype.Service;

@Service
public class LivroService {

    private final LivroRepository livroRepository;
    private final AutorRepository autorRepository;

    public LivroService(LivroRepository livroRepository, AutorRepository autorRepository) {
        this.livroRepository = livroRepository;
        this.autorRepository = autorRepository;
    }

    public PaginaDeLivros buscarComFiltro(FiltroLivro filtro, int pagina, int tamanho) {
        return livroRepository.buscarComFiltro(filtro, pagina, tamanho);
    }

    public Livro buscarPorId(Long id) {
        return livroRepository.buscarPorId(id)
                .orElseThrow(() -> new LivroNaoEncontradoException(id));
    }

    public Livro criar(LivroRequest request) {
        if (!autorRepository.existePorId(request.autorId())) {
            throw new AutorNaoEncontradoException(request.autorId());
        }

        Long id = livroRepository.inserir(
                request.titulo(), request.isbn(), request.anoPublicacao(), request.autorId());

        return buscarPorId(id);
    }
}
```

Note a validação `existePorId()`: antes de criar um livro, o `Service` confirma que o autor informado realmente existe, lançando uma exception de negócio **clara** (`AutorNaoEncontradoException`) em vez de deixar o banco rejeitar a operação com uma violação de foreign key genérica (que também seria capturada, mas geraria uma mensagem de erro menos amigável).

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/livro/LivroController.java`

```java
package com.cursospringjdbc.biblioteca.livro;

import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.net.URI;

@RestController
@RequestMapping("/api/livros")
public class LivroController {

    private final LivroService livroService;

    public LivroController(LivroService livroService) {
        this.livroService = livroService;
    }

    @GetMapping
    public PaginaDeLivros listar(
            @RequestParam(required = false) String titulo,
            @RequestParam(required = false) Long autorId,
            @RequestParam(required = false) Integer ano,
            @RequestParam(defaultValue = "0") int pagina,
            @RequestParam(defaultValue = "10") int tamanho) {

        FiltroLivro filtro = new FiltroLivro(titulo, autorId, ano);
        return livroService.buscarComFiltro(filtro, pagina, tamanho);
    }

    @GetMapping("/{id}")
    public Livro buscarPorId(@PathVariable Long id) {
        return livroService.buscarPorId(id);
    }

    @PostMapping
    public ResponseEntity<Livro> criar(@Valid @RequestBody LivroRequest request) {
        Livro livro = livroService.criar(request);
        return ResponseEntity.created(URI.create("/api/livros/" + livro.id())).body(livro);
    }
}
```

## Módulo Empréstimo (a regra de negócio central do sistema)

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/emprestimo/Emprestimo.java`

```java
package com.cursospringjdbc.biblioteca.emprestimo;

import java.time.LocalDateTime;

public record Emprestimo(
        Long id, Long exemplarId, Long membroId,
        LocalDateTime dataEmprestimo, LocalDateTime dataDevolucao
) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/emprestimo/EmprestimoRepository.java`

```java
package com.cursospringjdbc.biblioteca.emprestimo;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import java.sql.PreparedStatement;
import java.sql.Statement;

@Repository
public class EmprestimoRepository {

    private final JdbcTemplate jdbcTemplate;

    public EmprestimoRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public Long registrarEmprestimo(Long exemplarId, Long membroId) {
        String sql = "INSERT INTO emprestimo (exemplar_id, membro_id) VALUES (?, ?)";
        KeyHolder keyHolder = new GeneratedKeyHolder();

        jdbcTemplate.update(connection -> {
            PreparedStatement statement = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS);
            statement.setLong(1, exemplarId);
            statement.setLong(2, membroId);
            return statement;
        }, keyHolder);

        return keyHolder.getKey().longValue();
    }

    public int registrarDevolucao(Long emprestimoId) {
        String sql = "UPDATE emprestimo SET data_devolucao = NOW() WHERE id = ? AND data_devolucao IS NULL";
        return jdbcTemplate.update(sql, emprestimoId);
    }

    public int atualizarStatusExemplar(Long exemplarId, String novoStatus) {
        String sql = "UPDATE exemplar SET status = ? WHERE id = ? AND status != ?";
        return jdbcTemplate.update(sql, novoStatus, exemplarId, novoStatus);
    }

    public String buscarStatusExemplar(Long exemplarId) {
        String sql = "SELECT status FROM exemplar WHERE id = ?";
        return jdbcTemplate.queryForObject(sql, String.class, exemplarId);
    }

    public Long buscarExemplarPorEmprestimo(Long emprestimoId) {
        String sql = "SELECT exemplar_id FROM emprestimo WHERE id = ?";
        return jdbcTemplate.queryForObject(sql, Long.class, emprestimoId);
    }
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/emprestimo/ExemplarIndisponivelException.java`

```java
package com.cursospringjdbc.biblioteca.emprestimo;

public class ExemplarIndisponivelException extends RuntimeException {
    public ExemplarIndisponivelException(Long exemplarId) {
        super("Exemplar " + exemplarId + " não está disponível para empréstimo");
    }
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/emprestimo/EmprestimoJaDevolvidoException.java`

```java
package com.cursospringjdbc.biblioteca.emprestimo;

public class EmprestimoJaDevolvidoException extends RuntimeException {
    public EmprestimoJaDevolvidoException(Long emprestimoId) {
        super("Empréstimo " + emprestimoId + " já foi devolvido (ou não existe)");
    }
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/emprestimo/EmprestimoService.java`

```java
package com.cursospringjdbc.biblioteca.emprestimo;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class EmprestimoService {

    private final EmprestimoRepository emprestimoRepository;

    public EmprestimoService(EmprestimoRepository emprestimoRepository) {
        this.emprestimoRepository = emprestimoRepository;
    }

    @Transactional
    public Long emprestar(Long exemplarId, Long membroId) {
        int linhasAfetadas = emprestimoRepository.atualizarStatusExemplar(exemplarId, "EMPRESTADO");

        String statusAtual = emprestimoRepository.buscarStatusExemplar(exemplarId);
        if (!"EMPRESTADO".equals(statusAtual) || linhasAfetadas == 0) {
            throw new ExemplarIndisponivelException(exemplarId);
        }

        return emprestimoRepository.registrarEmprestimo(exemplarId, membroId);
    }

    @Transactional
    public void devolver(Long emprestimoId) {
        int linhasAfetadas = emprestimoRepository.registrarDevolucao(emprestimoId);

        if (linhasAfetadas == 0) {
            throw new EmprestimoJaDevolvidoException(emprestimoId);
        }

        Long exemplarId = emprestimoRepository.buscarExemplarPorEmprestimo(emprestimoId);
        emprestimoRepository.atualizarStatusExemplar(exemplarId, "DISPONIVEL");
    }
}
```

Note, mais uma vez, o padrão de `UPDATE ... WHERE status != ?` combinado com `@Transactional` (Módulo 7): se duas requisições tentarem emprestar o **mesmo exemplar** simultaneamente, apenas uma delas vai conseguir efetivamente mudar o status (a condição do `WHERE` protege contra a *race condition*), e a outra vai cair no bloco de `ExemplarIndisponivelException` — tudo isso de forma segura mesmo sob concorrência real.

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/emprestimo/EmprestimoRequest.java`

```java
package com.cursospringjdbc.biblioteca.emprestimo;

import jakarta.validation.constraints.NotNull;

public record EmprestimoRequest(
        @NotNull(message = "O exemplar é obrigatório") Long exemplarId,
        @NotNull(message = "O membro é obrigatório") Long membroId
) {
}
```

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/emprestimo/EmprestimoController.java`

```java
package com.cursospringjdbc.biblioteca.emprestimo;

import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.net.URI;
import java.util.Map;

@RestController
@RequestMapping("/api/emprestimos")
public class EmprestimoController {

    private final EmprestimoService emprestimoService;

    public EmprestimoController(EmprestimoService emprestimoService) {
        this.emprestimoService = emprestimoService;
    }

    @PostMapping
    public ResponseEntity<Map<String, Long>> emprestar(@Valid @RequestBody EmprestimoRequest request) {
        Long id = emprestimoService.emprestar(request.exemplarId(), request.membroId());
        return ResponseEntity.created(URI.create("/api/emprestimos/" + id)).body(Map.of("id", id));
    }

    @PostMapping("/{id}/devolucao")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void devolver(@PathVariable Long id) {
        emprestimoService.devolver(id);
    }
}
```

## Handler global (consolidando o Módulo 8)

Arquivo: `src/main/java/com/cursospringjdbc/biblioteca/shared/GlobalExceptionHandler.java`

```java
package com.cursospringjdbc.biblioteca.shared;

import com.cursospringjdbc.biblioteca.autor.AutorNaoEncontradoException;
import com.cursospringjdbc.biblioteca.emprestimo.EmprestimoJaDevolvidoException;
import com.cursospringjdbc.biblioteca.emprestimo.ExemplarIndisponivelException;
import com.cursospringjdbc.biblioteca.livro.LivroNaoEncontradoException;
import org.springframework.dao.DuplicateKeyException;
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

    @ExceptionHandler({AutorNaoEncontradoException.class, LivroNaoEncontradoException.class})
    public ResponseEntity<Map<String, Object>> tratarNaoEncontrado(RuntimeException e) {
        return construirResposta(HttpStatus.NOT_FOUND, "Recurso não encontrado", e.getMessage());
    }

    @ExceptionHandler(ExemplarIndisponivelException.class)
    public ResponseEntity<Map<String, Object>> tratarExemplarIndisponivel(ExemplarIndisponivelException e) {
        return construirResposta(HttpStatus.CONFLICT, "Exemplar indisponível", e.getMessage());
    }

    @ExceptionHandler(EmprestimoJaDevolvidoException.class)
    public ResponseEntity<Map<String, Object>> tratarEmprestimoJaDevolvido(EmprestimoJaDevolvidoException e) {
        return construirResposta(HttpStatus.CONFLICT, "Empréstimo inválido", e.getMessage());
    }

    @ExceptionHandler(DuplicateKeyException.class)
    public ResponseEntity<Map<String, Object>> tratarDuplicidade(DuplicateKeyException e) {
        return construirResposta(HttpStatus.CONFLICT, "Registro duplicado",
                "Já existe um registro com esses dados (verifique campos únicos como ISBN ou e-mail).");
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> tratarValidacao(MethodArgumentNotValidException e) {
        Map<String, String> erros = e.getBindingResult().getFieldErrors().stream()
                .collect(Collectors.toMap(
                        fe -> fe.getField(), fe -> fe.getDefaultMessage(),
                        (m1, m2) -> m1, LinkedHashMap::new));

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

> Por limite de espaço deste capítulo, os módulos `Exemplar` e `Membro` seguem exatamente o mesmo padrão do módulo `Autor` (Repository, Service, Controller, Request, exception de "não encontrado") — implemente-os como exercício prático a seguir, usando os módulos já construídos como referência direta.

## Resumo do capítulo

- Implementamos o CRUD completo de `Autor` e `Livro`, incluindo filtros combináveis dinamicamente e paginação com contagem total.
- Implementamos a regra de negócio central do sistema (`emprestar`/`devolver`), usando `@Transactional` e `UPDATE` condicional para proteção contra concorrência (Módulo 7).
- Consolidamos o tratamento de exceções em um único `GlobalExceptionHandler` (Módulo 8).
- Reforçamos o uso de `NamedParameterJdbcTemplate` (Módulo 6) para SQL dinâmico com filtros opcionais.

## Exercícios

1. Implemente completamente os módulos `Exemplar` e `Membro`, seguindo o padrão do módulo `Autor`.
2. Adicione ao `LivroRepository.buscarComFiltro()` um novo filtro opcional: `apenasComExemplarDisponivel` (booleano), que, quando verdadeiro, retorna apenas livros com pelo menos um exemplar `DISPONIVEL` (dica: você vai precisar de um `EXISTS` correlacionado, ou um `INNER JOIN` adicional com `DISTINCT`).
3. Implemente um endpoint `GET /api/emprestimos/membro/{membroId}` que liste todos os empréstimos em aberto de um membro, com o título do livro incluído (JOIN entre `emprestimo`, `exemplar` e `livro`).
4. Teste manualmente, via `curl`, o fluxo completo: criar um empréstimo, tentar emprestar o mesmo exemplar novamente (deve falhar com 409), devolver o empréstimo, e então emprestar o mesmo exemplar com sucesso.

## Desafio

Adicione uma regra de negócio: um membro não pode ter mais de **3 empréstimos em aberto simultaneamente**. Implemente essa validação em `EmprestimoService.emprestar()`, lançando uma nova exception `LimiteDeEmprestimosExcedidoException` quando a regra for violada, e trate-a no `GlobalExceptionHandler`. Escreva também um teste de integração (com Testcontainers, como visto no Capítulo 12) que comprove essa regra.
