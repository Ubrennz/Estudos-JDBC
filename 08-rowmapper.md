# Capítulo 8 — RowMapper, BeanPropertyRowMapper e RowMapper Customizado

## Objetivos

- Entender profundamente a interface `RowMapper<T>`.
- Usar `BeanPropertyRowMapper` para mapeamento automático via reflection.
- Escrever `RowMapper` customizado para casos que fogem do mapeamento trivial.
- Saber decidir, com critério, quando usar cada abordagem.
- Mapear enums, relacionamentos simples e colunas com nomes diferentes dos campos Java.

## Pré-requisitos

- Módulo 2 completo.

## Explicação curta

Já usamos `RowMapper` de forma implícita (via lambda) e explícita (via classe `ProdutoRowMapper`) nos capítulos anteriores. Agora vamos formalizar:

```java
public interface RowMapper<T> {
    T mapRow(ResultSet rs, int rowNum) throws SQLException;
}
```

É uma interface funcional com um único método: recebe o `ResultSet` **já posicionado na linha atual** (o `JdbcTemplate` chama `resultSet.next()` para você, internamente, antes de invocar `mapRow`) e o índice da linha (`rowNum`, começando em 0), e deve retornar um objeto `T` totalmente construído.

Existem três formas principais de obter um `RowMapper`:

1. **Lambda inline** (visto nos capítulos anteriores) — bom para casos únicos e simples.
2. **Classe própria implementando `RowMapper<T>`** (como `ProdutoRowMapper`) — bom quando o mapeamento é reutilizado em vários lugares.
3. **`BeanPropertyRowMapper<T>`** — mapeamento automático via reflection, baseado na convenção de nomes.

## Prática

### 1. `BeanPropertyRowMapper` — mapeamento automático

`BeanPropertyRowMapper<T>` usa reflection para casar automaticamente **nomes de colunas** do `ResultSet` com **propriedades** da classe `T`, convertendo `snake_case` (padrão de nomenclatura de colunas no PostgreSQL) para `camelCase` (padrão em Java) automaticamente.

Para funcionar com um `record`, o Spring precisa conseguir instanciar via um construtor cujos parâmetros batem com as colunas. Vamos testar:

```java
public List<Produto> listarTodosComBeanPropertyRowMapper() {
    String sql = "SELECT id, nome, preco, criado_em FROM produto ORDER BY id";
    RowMapper<Produto> rowMapper = new DataClassRowMapper<>(Produto.class);
    return jdbcTemplate.query(sql, rowMapper);
}
```

> **Nota importante sobre records**: `BeanPropertyRowMapper` foi originalmente desenhado para JavaBeans tradicionais (com getters/setters e construtor sem argumentos). Para `records` (imutáveis, sem setters), o Spring Framework oferece a classe irmã `DataClassRowMapper<T>`, que reconhece construtores de records e classes Kotlin `data class`, casando os parâmetros do construtor com as colunas do `ResultSet` pelo nome. É essa a classe correta a usar com records — usar `BeanPropertyRowMapper` diretamente em um record vai falhar, pois ele tenta usar um construtor sem argumentos seguido de setters, que records não possuem.

Repare que a coluna `criado_em` (snake_case) é automaticamente associada ao componente `criadoEm` (camelCase) do record `Produto` — essa conversão de nomenclatura acontece automaticamente.

### 2. Quando `DataClassRowMapper`/`BeanPropertyRowMapper` NÃO é suficiente

O mapeamento automático funciona bem quando **os nomes batem** (ou seguem a convenção snake_case ↔ camelCase) e os **tipos são diretamente compatíveis**. Ele passa a ser insuficiente quando:

- Uma coluna tem um nome completamente diferente do campo Java (ex: coluna `qtd_estoque`, campo `quantidadeDisponivel`).
- Você precisa de lógica de conversão (ex: transformar uma `String` do banco em um `enum`).
- Um campo do objeto Java **não vem direto de uma coluna**, mas é calculado a partir de várias colunas.
- Você quer popular um objeto aninhado (ex: `Produto` contendo um objeto `Categoria` dentro dele, a partir de um JOIN — veremos isso com detalhes no Módulo 5).

### 3. Exemplo prático: RowMapper customizado com enum

Vamos expandir nosso domínio adicionando uma coluna de status ao produto. Primeiro, uma nova migration:

Arquivo: `src/main/resources/db/migration/V3__adicionar_status_produto.sql`

```sql
ALTER TABLE produto
    ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'ATIVO';

ALTER TABLE produto
    ADD CONSTRAINT chk_status_valido
    CHECK (status IN ('ATIVO', 'INATIVO', 'DESCONTINUADO'));
```

Agora o enum Java:

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/StatusProduto.java`

```java
package com.cursospringjdbc.api.produto;

public enum StatusProduto {
    ATIVO,
    INATIVO,
    DESCONTINUADO
}
```

O record `Produto` atualizado:

Arquivo: `src/main/java/com/cursospringjdbc/api/produto/Produto.java`

```java
package com.cursospringjdbc.api.produto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record Produto(
        Long id,
        String nome,
        BigDecimal preco,
        LocalDateTime criadoEm,
        StatusProduto status
) {
}
```

E o `RowMapper` customizado, agora convertendo explicitamente a `String` do banco para o enum Java:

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
                resultSet.getObject("criado_em", LocalDateTime.class),
                StatusProduto.valueOf(resultSet.getString("status"))
        );
    }
}
```

Aqui fica evidente **por que** um `RowMapper` customizado continua sendo necessário mesmo em projetos que usam bastante mapeamento automático: a conversão `String` → `enum` (`StatusProduto.valueOf(...)`) é uma lógica que o `DataClassRowMapper` não sabe fazer sozinho por padrão para todo tipo de enum/coluna — nesse caso específico, inclusive, o Spring até consegue mapear enums simples automaticamente, mas assim que a lógica de conversão exigir qualquer tratamento adicional (valores nulos com fallback, strings em formatos diferentes, agregação de colunas), o `RowMapper` manual é obrigatório.

### 4. RowMapper customizado com valores calculados

```java
public class ProdutoComDestaqueRowMapper implements RowMapper<ProdutoComDestaque> {

    private static final BigDecimal LIMITE_PRODUTO_PREMIUM = new BigDecimal("1000.00");

    @Override
    public ProdutoComDestaque mapRow(ResultSet resultSet, int rowNum) throws SQLException {
        BigDecimal preco = resultSet.getBigDecimal("preco");
        boolean premium = preco.compareTo(LIMITE_PRODUTO_PREMIUM) >= 0;

        return new ProdutoComDestaque(
                resultSet.getLong("id"),
                resultSet.getString("nome"),
                preco,
                premium
        );
    }
}

record ProdutoComDestaque(Long id, String nome, BigDecimal preco, boolean premium) {}
```

Aqui, o campo `premium` não existe como coluna no banco — ele é **calculado** dentro do próprio `RowMapper`, a partir do valor de `preco`. Isso é impossível de fazer com mapeamento automático (`DataClassRowMapper`), e é exatamente o tipo de flexibilidade que torna o `RowMapper` manual indispensável no dia a dia profissional.

## Comparativo: RowMapper manual vs automático

| Critério | `DataClassRowMapper`/`BeanPropertyRowMapper` | `RowMapper` manual |
|---|---|---|
| Velocidade de escrita | Muito rápida (zero código) | Requer escrever o mapeamento |
| Performance em runtime | Levemente mais lenta (usa reflection) | Mais rápida (sem reflection) |
| Nomes de coluna diferentes dos campos | Não resolve sozinho (precisa de alias no SQL) | Resolve facilmente |
| Conversões/lógica customizada | Não suporta | Suporta totalmente |
| Campos calculados | Não suporta | Suporta totalmente |
| Legibilidade em objetos simples | Ótima | Boa, mas mais verbosa |

**Recomendação prática**: em projetos profissionais, é comum usar `DataClassRowMapper`/`BeanPropertyRowMapper` para telas de consulta simples (relatórios, listagens administrativas) e `RowMapper` manual para as entidades centrais do domínio, onde controle e clareza importam mais do que economizar algumas linhas.

## Resumo do capítulo

- `RowMapper<T>` é uma interface funcional com o método `mapRow(ResultSet, int)`.
- `DataClassRowMapper` (para records/data classes) e `BeanPropertyRowMapper` (para JavaBeans tradicionais) mapeiam automaticamente via reflection, casando `snake_case` com `camelCase`.
- `RowMapper` customizado é necessário para: nomes de colunas divergentes, conversões (ex: `String` → `enum`), campos calculados, e estruturas aninhadas.
- Escolher entre automático e manual é uma decisão de trade-off entre produtividade e controle — não existe resposta única certa.

## Exercícios

1. Crie a entidade `Categoria(Long id, String nome)` e um `RowMapper` manual para ela.
2. Teste `DataClassRowMapper` na entidade `Categoria` e confirme que funciona sem nenhum código adicional (já que os nomes batem perfeitamente).
3. Modifique `ProdutoRowMapper` para tratar o caso em que a coluna `status` no banco esteja `NULL` (adicione uma lógica de fallback para `StatusProduto.ATIVO` quando isso ocorrer), mesmo que a constraint atual não permita isso — pense em como o código ficaria mais defensivo.
4. Explique, com suas palavras, por que `BeanPropertyRowMapper` (a versão para JavaBeans) exige um construtor sem argumentos e setters, enquanto `DataClassRowMapper` não exige.

## Desafio

Crie uma consulta que traga produtos com uma coluna adicional calculada no próprio SQL (`SELECT *, (preco * 0.9) AS preco_com_desconto FROM produto`), e escreva um `RowMapper` manual para uma classe `ProdutoComDesconto` que tenha tanto o `preco` original quanto o `precoComDesconto`. Pense em por que, mesmo sendo um valor "calculado", faz mais sentido aqui calcular no SQL do que em Java (dica: pense em quem faz esse cálculo de forma mais eficiente quando há milhares de linhas).
