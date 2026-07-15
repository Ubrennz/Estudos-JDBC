# Capítulo 17 — Projeto Final (Parte 3): Testes e Conclusão do Curso

## Objetivos

- Escrever testes de integração para as regras de negócio mais críticas do sistema.
- Revisar, de forma consolidada, tudo o que foi aprendido ao longo do curso.
- Entender os próximos passos para continuar evoluindo como desenvolvedor Spring JDBC.

## Pré-requisitos

- Capítulos 15 e 16 concluídos.

## Testes de integração do sistema de biblioteca

Vamos testar a regra de negócio mais importante do sistema: o fluxo de empréstimo e devolução, incluindo o cenário de concorrência (dois empréstimos simultâneos do mesmo exemplar).

Arquivo: `src/test/java/com/cursospringjdbc/biblioteca/emprestimo/EmprestimoServiceTest.java`

```java
package com.cursospringjdbc.biblioteca.emprestimo;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertThrows;

@SpringBootTest
@Testcontainers
class EmprestimoServiceTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @DynamicPropertySource
    static void configurarDatasource(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private EmprestimoService emprestimoService;

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Test
    void deveEmprestarERegistrarExemplarComoEmprestado() {
        Long exemplarId = 1L; // exemplar de 'Dom Casmurro', populado na migration V6
        Long membroId = 1L;

        Long emprestimoId = emprestimoService.emprestar(exemplarId, membroId);

        String status = jdbcTemplate.queryForObject(
                "SELECT status FROM exemplar WHERE id = ?", String.class, exemplarId);

        assertThat(emprestimoId).isNotNull();
        assertThat(status).isEqualTo("EMPRESTADO");
    }

    @Test
    void naoDevePermitirEmprestarExemplarJaEmprestado() {
        Long exemplarId = 2L;
        Long membroId = 1L;

        emprestimoService.emprestar(exemplarId, membroId);

        assertThrows(ExemplarIndisponivelException.class, () ->
                emprestimoService.emprestar(exemplarId, 2L));
    }

    @Test
    void deveDevolverERegistrarExemplarComoDisponivelNovamente() {
        Long exemplarId = 3L;
        Long membroId = 1L;

        Long emprestimoId = emprestimoService.emprestar(exemplarId, membroId);
        emprestimoService.devolver(emprestimoId);

        String status = jdbcTemplate.queryForObject(
                "SELECT status FROM exemplar WHERE id = ?", String.class, exemplarId);

        assertThat(status).isEqualTo("DISPONIVEL");
    }

    @Test
    void naoDevePermitirDevolverODuasVezesOMesmoEmprestimo() {
        Long exemplarId = 4L;
        Long membroId = 1L;

        Long emprestimoId = emprestimoService.emprestar(exemplarId, membroId);
        emprestimoService.devolver(emprestimoId);

        assertThrows(EmprestimoJaDevolvidoException.class, () ->
                emprestimoService.devolver(emprestimoId));
    }
}
```

Esses quatro testes cobrem exatamente as quatro combinações relevantes da regra de negócio: emprestar com sucesso, tentar emprestar um exemplar já emprestado, devolver com sucesso, e tentar devolver duas vezes. Esse é o nível de cobertura que se espera de regras de negócio críticas em um sistema profissional — não é necessário testar exaustivamente todo getter/setter trivial, mas toda regra que envolve dinheiro, estoque, concorrência ou estado (como esta) merece testes de integração reais.

## Testes de filtros e paginação

Arquivo: `src/test/java/com/cursospringjdbc/biblioteca/livro/LivroRepositoryTest.java`

```java
package com.cursospringjdbc.biblioteca.livro;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Testcontainers
class LivroRepositoryTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @DynamicPropertySource
    static void configurarDatasource(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private LivroRepository livroRepository;

    @Test
    void deveFiltrarPorTituloContendo() {
        FiltroLivro filtro = new FiltroLivro("casmurro", null, null);
        PaginaDeLivros pagina = livroRepository.buscarComFiltro(filtro, 0, 10);

        assertThat(pagina.conteudo()).hasSize(1);
        assertThat(pagina.conteudo().get(0).titulo()).isEqualTo("Dom Casmurro");
    }

    @Test
    void deveFiltrarPorAutorId() {
        FiltroLivro filtro = new FiltroLivro(null, 3L, null); // George Orwell
        PaginaDeLivros pagina = livroRepository.buscarComFiltro(filtro, 0, 10);

        assertThat(pagina.conteudo()).hasSize(2); // 1984 e A Revolução dos Bichos
        assertThat(pagina.totalDeRegistros()).isEqualTo(2);
    }

    @Test
    void devePaginarCorretamente() {
        FiltroLivro semFiltro = new FiltroLivro(null, null, null);
        PaginaDeLivros primeiraPagina = livroRepository.buscarComFiltro(semFiltro, 0, 2);

        assertThat(primeiraPagina.conteudo()).hasSize(2);
        assertThat(primeiraPagina.totalDeRegistros()).isEqualTo(5); // total de livros na migration V6
    }
}
```

## Revisão consolidada do curso

Percorremos, ao longo de 10 módulos, uma trilha completa do Spring JDBC:

- **Módulo 1**: entendemos por que o JDBC puro é doloroso em projetos reais, e como o Spring JDBC resolve isso mantendo você no controle total do SQL — diferente de Hibernate/Spring Data JPA.
- **Módulo 2**: dominamos o `JdbcTemplate` — `query()`, `queryForObject()`, `queryForList()`, `queryForMap()`, `update()`, `batchUpdate()`, `execute()`.
- **Módulo 3**: aprendemos a diferença entre mapeamento automático (`DataClassRowMapper`) e `RowMapper` manual, e quando cada um faz sentido.
- **Módulo 4**: construímos uma API REST completa e profissional, com separação clara de Controller/Service/Repository/DTO.
- **Módulo 5**: exploramos o poder total do SQL — JOINs, GROUP BY, subqueries, CTEs e views — sem as limitações de um ORM.
- **Módulo 6**: resolvemos os problemas de parâmetros posicionais com `NamedParameterJdbcTemplate`, especialmente para `IN` e SQL dinâmico.
- **Módulo 7**: garantimos atomicidade com `@Transactional`, entendendo commit, rollback e suas armadilhas (exceptions checked, self-invocation).
- **Módulo 8**: tratamos exceções de forma profissional, traduzindo exceptions técnicas (`DataAccessException`) em exceptions de domínio.
- **Módulo 9**: otimizamos performance com batch, paginação (incluindo keyset), streaming, e aprendemos a identificar e evitar N+1.
- **Módulo 10**: consolidamos tudo em um projeto real e completo, com relacionamentos, filtros dinâmicos, regras de negócio com concorrência, e testes de integração com Testcontainers.

## Quando escolher Spring JDBC (revisão final)

Agora que você completou o curso, veja esta comparação final, com mais propriedade do que no Capítulo 1:

**Escolha Spring JDBC quando:**
- Você precisa de controle total e previsível sobre o SQL executado (relatórios complexos, dashboards, otimizações finas).
- Performance e baixo overhead são prioridades críticas.
- O time tem forte conhecimento de SQL e prefere trabalhar diretamente com ele.
- Você quer evitar a complexidade de gerenciamento de estado do Hibernate (contexto de persistência, lazy loading, dirty checking).

**Considere Spring Data JPA/Hibernate quando:**
- O domínio tem muitos relacionamentos complexos e você valoriza produtividade em CRUDs simples acima de controle fino de SQL.
- O time está mais confortável com abstrações de ORM do que com SQL manual.
- Cache de segundo nível e outras otimizações específicas de ORM trazem valor real ao seu caso de uso.

Muitos sistemas profissionais, inclusive, **combinam as duas abordagens**: Spring Data JPA para o CRUD simples da maior parte das entidades, e Spring JDBC (via `JdbcTemplate`) para consultas específicas de relatórios e operações que exigem controle fino — ambos coexistem perfeitamente na mesma aplicação Spring Boot.

## Próximos passos

Para continuar evoluindo a partir daqui, considere aprofundar-se em:

- **Spring Data JDBC**: uma camada intermediária entre Spring JDBC puro e Spring Data JPA, que adiciona repositórios estilo `CrudRepository` sobre o `JdbcTemplate`, sem o overhead completo de um ORM.
- **Migrations avançadas com Flyway**: versionamento de schema em times grandes, estratégias de rollback de migrations, e testes de migration.
- **Observabilidade**: métricas de consultas lentas, tracing distribuído (o novo starter `spring-boot-starter-opentelemetry`, introduzido no Spring Boot 4.0), e logging estruturado.
- **Testes de carga**: ferramentas como k6 ou Gatling para validar o comportamento da API sob alta concorrência real, indo além dos testes de integração vistos neste curso.

## Resumo do capítulo

- Testamos as regras de negócio críticas do projeto final (empréstimo/devolução) com Testcontainers, cobrindo os casos de sucesso e falha.
- Testamos filtros combináveis e paginação do módulo de livros.
- Revisamos consolidadamente os 10 módulos do curso.
- Discutimos quando escolher Spring JDBC vs Spring Data JPA/Hibernate, com critérios práticos.
- Indicamos caminhos de aprofundamento para depois deste curso.

## Exercícios finais

1. Complete a suíte de testes do projeto final, cobrindo os módulos `Autor`, `Livro`, `Exemplar` e `Membro` que você implementou como exercício no Capítulo 16.
2. Revise todo o código do projeto final em busca de métodos que ainda usam `queryForObject`/`update` de forma que poderiam se beneficiar de `NamedParameterJdbcTemplate` (Módulo 6), e refatore-os.
3. Adicione um `EXPLAIN ANALYZE` (Módulo 9) na consulta de `LivroRepository.buscarComFiltro()` com uma tabela populada com milhares de registros de teste, e confirme se os índices criados nas migrations estão sendo usados.
4. Escreva, com suas próprias palavras (sem consultar o curso), uma explicação de por que `queryForObject()` lança exception em vez de retornar `null` — esse é um dos conceitos mais importantes do curso inteiro.

## Desafio final

Implemente a regra de negócio do limite de 3 empréstimos simultâneos por membro (proposta como desafio no Capítulo 16), incluindo:

- A exception de domínio `LimiteDeEmprestimosExcedidoException`.
- A validação no `EmprestimoService`, usando uma consulta `COUNT(*)` para contar empréstimos em aberto (`data_devolucao IS NULL`) do membro.
- O tratamento no `GlobalExceptionHandler`, retornando `422 Unprocessable Entity`.
- Um teste de integração completo, cobrindo tanto o caso de sucesso (membro com menos de 3 empréstimos) quanto o caso de falha (membro tentando um 4º empréstimo simultâneo).

Parabéns por concluir o curso completo de Spring JDBC — você agora tem uma base sólida e profissional para desenvolver APIs REST com acesso direto e eficiente a bancos de dados relacionais, sem depender de Spring Data JPA.
