# Capítulo 12 — Transações com @Transactional

## Objetivos

- Entender o que é uma transação e por que ela importa em operações com múltiplos passos.
- Usar `@Transactional` para garantir atomicidade entre várias operações de banco.
- Entender commit e rollback automáticos.
- Configurar rollback para exceptions checked (comportamento padrão só cobre unchecked).
- Reconhecer a armadilha do "self-invocation" com `@Transactional`.

## Pré-requisitos

- Módulos 1 a 6 completos.

## Explicação curta

Uma **transação** é um conjunto de operações no banco que deve ser tratado como uma **unidade atômica**: ou todas as operações são aplicadas com sucesso (**commit**), ou nenhuma delas é aplicada (**rollback**), mesmo que algumas já tenham sido executadas parcialmente antes do erro.

O exemplo clássico é uma transferência bancária: debitar de uma conta e creditar em outra precisam acontecer **juntas** — se o crédito falhar depois que o débito já foi feito, o sistema não pode "esquecer" de desfazer o débito.

No Spring, isso é resolvido com a anotação `@Transactional`, que envolve o método em uma transação gerenciada pelo Spring: se o método terminar normalmente, o Spring faz **commit**; se uma exception (unchecked, por padrão) for lançada, o Spring faz **rollback** automaticamente.

## Prática

### Passo 1 — Um cenário real: criar pedido com baixa de estoque

Vamos modelar um cenário onde a atomicidade é essencial: criar um **pedido** e, ao mesmo tempo, dar baixa no estoque do produto. Se o estoque for insuficiente, nada deve ser salvo.

Arquivo: `src/main/resources/db/migration/V6__criar_tabelas_pedido_e_estoque.sql`

```sql
ALTER TABLE produto
    ADD COLUMN estoque INTEGER NOT NULL DEFAULT 0;

UPDATE produto SET estoque = 50;

CREATE TABLE pedido (
    id BIGSERIAL PRIMARY KEY,
    produto_id BIGINT NOT NULL REFERENCES produto(id),
    quantidade INTEGER NOT NULL CHECK (quantidade > 0),
    criado_em TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### Passo 2 — Exception de negócio para estoque insuficiente

Arquivo: `src/main/java/com/cursospringjdbc/api/pedido/EstoqueInsuficienteException.java`

```java
package com.cursospringjdbc.api.pedido;

public class EstoqueInsuficienteException extends RuntimeException {

    public EstoqueInsuficienteException(Long produtoId, int solicitado, int disponivel) {
        super("Estoque insuficiente para o produto " + produtoId +
                ": solicitado " + solicitado + ", disponível " + disponivel);
    }
}
```

Repare que essa é uma `RuntimeException` (unchecked) — isso é importante, e vamos explicar por quê já já.

### Passo 3 — Repository de Pedido

Arquivo: `src/main/java/com/cursospringjdbc/api/pedido/PedidoRepository.java`

```java
package com.cursospringjdbc.api.pedido;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import java.sql.PreparedStatement;
import java.sql.Statement;

@Repository
public class PedidoRepository {

    private final JdbcTemplate jdbcTemplate;

    public PedidoRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public Long criar(Long produtoId, int quantidade) {
        String sql = "INSERT INTO pedido (produto_id, quantidade) VALUES (?, ?)";
        KeyHolder keyHolder = new GeneratedKeyHolder();

        jdbcTemplate.update(connection -> {
            PreparedStatement statement = connection.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS);
            statement.setLong(1, produtoId);
            statement.setInt(2, quantidade);
            return statement;
        }, keyHolder);

        return keyHolder.getKey().longValue();
    }

    public Integer buscarEstoque(Long produtoId) {
        String sql = "SELECT estoque FROM produto WHERE id = ?";
        return jdbcTemplate.queryForObject(sql, Integer.class, produtoId);
    }

    public int darBaixaNoEstoque(Long produtoId, int quantidade) {
        String sql = "UPDATE produto SET estoque = estoque - ? WHERE id = ? AND estoque >= ?";
        return jdbcTemplate.update(sql, quantidade, produtoId, quantidade);
    }
}
```

Note o `UPDATE` de `darBaixaNoEstoque`: a condição `AND estoque >= ?` garante, **no próprio banco**, que a baixa só acontece se houver estoque suficiente — isso evita uma *race condition* (dois pedidos simultâneos "roubando" o mesmo estoque), que uma checagem feita apenas em Java (buscar estoque, comparar, depois atualizar) não conseguiria evitar sozinha.

### Passo 4 — Service com @Transactional

Arquivo: `src/main/java/com/cursospringjdbc/api/pedido/PedidoService.java`

```java
package com.cursospringjdbc.api.pedido;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class PedidoService {

    private final PedidoRepository pedidoRepository;

    public PedidoService(PedidoRepository pedidoRepository) {
        this.pedidoRepository = pedidoRepository;
    }

    @Transactional
    public Long criarPedido(Long produtoId, int quantidade) {
        int linhasAfetadas = pedidoRepository.darBaixaNoEstoque(produtoId, quantidade);

        if (linhasAfetadas == 0) {
            Integer estoqueAtual = pedidoRepository.buscarEstoque(produtoId);
            throw new EstoqueInsuficienteException(produtoId, quantidade, estoqueAtual);
        }

        return pedidoRepository.criar(produtoId, quantidade);
    }
}
```

Se `EstoqueInsuficienteException` for lançada, o Spring faz **rollback automático** de tudo que aconteceu dentro do método `criarPedido` — incluindo a baixa de estoque, caso ela já tenha sido parcialmente aplicada antes da exception. Como configuramos a baixa e a checagem no mesmo `UPDATE` condicional, na prática esse cenário específico já evita a inconsistência mesmo sem transação — mas o `@Transactional` continua essencial porque, se o `INSERT` do pedido falhar por qualquer outro motivo (erro de conexão, violação de constraint), a baixa de estoque **já aplicada** também precisa ser desfeita.

### Passo 5 — Testando o rollback na prática

Adicione um teste (usando JUnit 5 + Testcontainers, dependência já configurada no Capítulo 2):

Arquivo: `src/test/java/com/cursospringjdbc/api/pedido/PedidoServiceTest.java`

```java
package com.cursospringjdbc.api.pedido;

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
class PedidoServiceTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @DynamicPropertySource
    static void configurarDatasource(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private PedidoService pedidoService;

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Test
    void naoDeveCriarPedidoQuandoEstoqueForInsuficiente() {
        Long produtoId = 1L;
        int estoqueAntes = jdbcTemplate.queryForObject(
                "SELECT estoque FROM produto WHERE id = ?", Integer.class, produtoId);

        assertThrows(EstoqueInsuficienteException.class, () ->
                pedidoService.criarPedido(produtoId, estoqueAntes + 1000));

        int estoqueDepois = jdbcTemplate.queryForObject(
                "SELECT estoque FROM produto WHERE id = ?", Integer.class, produtoId);

        int totalPedidos = jdbcTemplate.queryForObject(
                "SELECT COUNT(*) FROM pedido WHERE produto_id = ?", Integer.class, produtoId);

        assertThat(estoqueDepois).isEqualTo(estoqueAntes);
        assertThat(totalPedidos).isZero();
    }
}
```

Esse teste usa **Testcontainers** para subir um PostgreSQL real em um container Docker isolado, exclusivamente para o teste — uma prática profissional muito mais confiável do que usar um banco em memória (como H2) que se comporta de forma diferente do PostgreSQL em produção.

### Passo 6 — A armadilha do rollback só para exceptions unchecked

Por padrão, `@Transactional` faz rollback **apenas para `RuntimeException` (unchecked) e `Error`**. Se você lançar uma exception **checked** (que estende `Exception` diretamente), o Spring **não** faz rollback por padrão:

```java
@Transactional
public void metodoComExceptionChecked() throws Exception {
    pedidoRepository.criar(1L, 5);
    throw new Exception("Isso NÃO causa rollback por padrão!");
}
```

Se você realmente precisar disso com uma exception checked, use o atributo `rollbackFor`:

```java
@Transactional(rollbackFor = Exception.class)
public void metodoComExceptionCheckedCorrigido() throws Exception {
    pedidoRepository.criar(1L, 5);
    throw new Exception("Agora isso causa rollback corretamente");
}
```

Na prática, a recomendação da maioria dos times profissionais é: **evite exceptions checked em código transacional**. Prefira sempre `RuntimeException` (como fizemos com `EstoqueInsuficienteException`), evitando essa armadilha completamente.

### Passo 7 — A armadilha do "self-invocation"

`@Transactional` funciona através de um **proxy** que o Spring cria em torno do bean. Isso significa que, se um método `@Transactional` for chamado **de dentro da mesma classe** (não através do proxy, mas via `this.metodo()`), a anotação **é ignorada silenciosamente**:

```java
@Service
public class PedidoService {

    @Transactional
    public void metodoExterno() {
        this.metodoInterno(); // @Transactional de metodoInterno() NÃO tem efeito aqui!
    }

    @Transactional
    public void metodoInterno() {
        // ...
    }
}
```

Isso acontece porque a chamada `this.metodoInterno()` não passa pelo proxy do Spring — ela é uma chamada Java direta, sem interceptação. A forma correta de resolver isso é mover `metodoInterno()` para **outro bean/classe**, de forma que a chamada passe pelo proxy gerenciado pelo Spring.

## Resumo do capítulo

- Transações garantem atomicidade: tudo ou nada.
- `@Transactional` faz commit automático ao final do método, e rollback automático em caso de `RuntimeException`/`Error`.
- Exceptions checked exigem `rollbackFor` explícito — por isso, prefira sempre `RuntimeException` em código transacional.
- `@Transactional` funciona via proxy; chamadas internas (`this.metodo()`) **não** acionam a transação — essa é uma das pegadinhas mais comuns do Spring.
- Testcontainers permite testar transações contra um PostgreSQL real, com muito mais confiabilidade do que bancos em memória.

## Exercícios

1. Implemente `cancelarPedido(Long pedidoId)`, que deve devolver a quantidade ao estoque e deletar o pedido, tudo dentro de uma única transação.
2. Force um erro proposital no meio de `criarPedido()` (por exemplo, lançando uma `RuntimeException` manualmente logo após `darBaixaNoEstoque()`), rode a aplicação e confirme, consultando o banco diretamente, que o estoque **não** foi alterado.
3. Escreva um exemplo (pode ser apenas descrito, sem implementar) de uma situação de self-invocation em algum código que você já escreveu neste curso.
4. Explique, com suas palavras, por que `AND estoque >= ?` no `UPDATE` de `darBaixaNoEstoque` é mais seguro contra concorrência do que fazer um `SELECT` seguido de um `UPDATE` separado.

## Desafio

Implemente um cenário de "transferência de estoque entre produtos" (`transferirEstoque(Long produtoOrigemId, Long produtoDestinoId, int quantidade)`), que debita de um produto e credita em outro, dentro de uma única transação. Adicione um teste com Testcontainers que force uma falha no meio da operação (ex: produto de destino inexistente) e confirme que **nenhuma** das duas alterações foi persistida.
