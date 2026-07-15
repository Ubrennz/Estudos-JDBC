# Capítulo 15 — Projeto Final (Parte 1): Modelagem do Sistema de Biblioteca

## Objetivos

- Aplicar tudo o que foi aprendido nos Módulos 1 a 9 em um projeto real e completo.
- Modelar um domínio com múltiplos relacionamentos (Autor, Livro, Exemplar, Empréstimo).
- Criar toda a estrutura de migrations do projeto final.
- Planejar a arquitetura de pacotes antes de escrever qualquer código de acesso a dados.

## Pré-requisitos

- Todos os módulos anteriores (1 a 9) concluídos.

## Explicação curta

Este é o projeto final do curso: um **Sistema de Gerenciamento de Biblioteca**, com CRUD completo, relacionamentos reais, filtros, paginação, validações e tratamento de erros — reunindo, em um único projeto coeso, tudo que foi ensinado nos módulos anteriores.

Vamos construir em três partes (três capítulos): modelagem (este capítulo), implementação completa (Capítulo 16) e testes + conclusão do curso (Capítulo 17).

## O domínio do projeto

- **Autor**: nome, nacionalidade.
- **Livro**: título, ISBN, ano de publicação, autor (relacionamento N:1 com Autor).
- **Exemplar**: uma cópia física de um livro (um livro pode ter vários exemplares). Tem um status (`DISPONIVEL`, `EMPRESTADO`, `EM_MANUTENCAO`).
- **Membro**: pessoa cadastrada que pode pegar livros emprestados.
- **Empréstimo**: registro de que um `Membro` pegou um `Exemplar` emprestado, com data de empréstimo e data de devolução (nula enquanto o livro não é devolvido).

### Diagrama de relacionamento (conceitual)

```
Autor (1) ────── (N) Livro (1) ────── (N) Exemplar (1) ────── (N) Empréstimo (N) ────── (1) Membro
```

## Passo 1 — Estrutura de pacotes planejada

```
com.cursospringjdbc.biblioteca
├── BibliotecaApplication.java
├── shared/
│   └── GlobalExceptionHandler.java
├── autor/
│   ├── Autor.java
│   ├── AutorRowMapper.java
│   ├── AutorRepository.java
│   ├── AutorService.java
│   ├── AutorController.java
│   ├── AutorRequest.java
│   └── AutorResponse.java
├── livro/
│   ├── Livro.java
│   ├── LivroComAutor.java
│   ├── LivroRowMapper.java
│   ├── LivroRepository.java
│   ├── LivroService.java
│   ├── LivroController.java
│   ├── LivroRequest.java
│   ├── LivroResponse.java
│   └── LivroNaoEncontradoException.java
├── exemplar/
│   ├── Exemplar.java
│   ├── StatusExemplar.java
│   ├── ExemplarRowMapper.java
│   ├── ExemplarRepository.java
│   ├── ExemplarService.java
│   ├── ExemplarController.java
│   └── ExemplarIndisponivelException.java
├── membro/
│   ├── Membro.java
│   ├── MembroRowMapper.java
│   ├── MembroRepository.java
│   ├── MembroService.java
│   ├── MembroController.java
│   └── MembroRequest.java
└── emprestimo/
    ├── Emprestimo.java
    ├── EmprestimoDetalhado.java
    ├── EmprestimoRowMapper.java
    ├── EmprestimoRepository.java
    ├── EmprestimoService.java
    ├── EmprestimoController.java
    ├── EmprestimoRequest.java
    └── EmprestimoJaDevolvidoException.java
```

Organizar por **feature** (pacote por domínio: `autor`, `livro`, `exemplar` etc.), em vez de por **camada técnica** (`repositories`, `services`, `controllers` como pacotes de topo), é a abordagem recomendada em projetos profissionais de médio/grande porte: tudo que diz respeito a "Livro" fica junto, facilitando localizar e entender o impacto de mudanças.

## Passo 2 — Migrations completas

Vamos criar um novo projeto do zero (reaproveitando a configuração do Capítulo 2 — Gradle Kotlin DSL, Spring Boot 4, Java 21, PostgreSQL, Flyway), com o nome `biblioteca-api`.

Arquivo: `src/main/resources/db/migration/V1__criar_tabela_autor.sql`

```sql
CREATE TABLE autor (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    nacionalidade VARCHAR(80) NOT NULL
);
```

Arquivo: `src/main/resources/db/migration/V2__criar_tabela_livro.sql`

```sql
CREATE TABLE livro (
    id BIGSERIAL PRIMARY KEY,
    titulo VARCHAR(200) NOT NULL,
    isbn VARCHAR(20) NOT NULL UNIQUE,
    ano_publicacao INTEGER NOT NULL CHECK (ano_publicacao > 0),
    autor_id BIGINT NOT NULL REFERENCES autor(id)
);

CREATE INDEX idx_livro_autor_id ON livro(autor_id);
```

Arquivo: `src/main/resources/db/migration/V3__criar_tabela_exemplar.sql`

```sql
CREATE TABLE exemplar (
    id BIGSERIAL PRIMARY KEY,
    livro_id BIGINT NOT NULL REFERENCES livro(id),
    status VARCHAR(20) NOT NULL DEFAULT 'DISPONIVEL'
        CHECK (status IN ('DISPONIVEL', 'EMPRESTADO', 'EM_MANUTENCAO'))
);

CREATE INDEX idx_exemplar_livro_id ON exemplar(livro_id);
```

Arquivo: `src/main/resources/db/migration/V4__criar_tabela_membro.sql`

```sql
CREATE TABLE membro (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    criado_em TIMESTAMP NOT NULL DEFAULT NOW()
);
```

Arquivo: `src/main/resources/db/migration/V5__criar_tabela_emprestimo.sql`

```sql
CREATE TABLE emprestimo (
    id BIGSERIAL PRIMARY KEY,
    exemplar_id BIGINT NOT NULL REFERENCES exemplar(id),
    membro_id BIGINT NOT NULL REFERENCES membro(id),
    data_emprestimo TIMESTAMP NOT NULL DEFAULT NOW(),
    data_devolucao TIMESTAMP
);

CREATE INDEX idx_emprestimo_exemplar_id ON emprestimo(exemplar_id);
CREATE INDEX idx_emprestimo_membro_id ON emprestimo(membro_id);
```

Arquivo: `src/main/resources/db/migration/V6__popular_dados_de_teste.sql`

```sql
INSERT INTO autor (nome, nacionalidade) VALUES
    ('Machado de Assis', 'Brasileira'),
    ('Clarice Lispector', 'Brasileira'),
    ('George Orwell', 'Britânica');

INSERT INTO livro (titulo, isbn, ano_publicacao, autor_id) VALUES
    ('Dom Casmurro', '9788525406958', 1899, 1),
    ('Memórias Póstumas de Brás Cubas', '9788508191074', 1881, 1),
    ('A Hora da Estrela', '9788532530808', 1977, 2),
    ('1984', '9788535914849', 1949, 3),
    ('A Revolução dos Bichos', '9788535909555', 1945, 3);

INSERT INTO exemplar (livro_id, status) VALUES
    (1, 'DISPONIVEL'), (1, 'DISPONIVEL'),
    (2, 'DISPONIVEL'),
    (3, 'DISPONIVEL'),
    (4, 'DISPONIVEL'), (4, 'DISPONIVEL'), (4, 'DISPONIVEL'),
    (5, 'DISPONIVEL');

INSERT INTO membro (nome, email) VALUES
    ('Ana Beatriz', 'ana.beatriz@email.com'),
    ('Carlos Eduardo', 'carlos.eduardo@email.com');
```

## Por que essa modelagem?

- **Livro vs Exemplar**: essa é uma decisão de modelagem intencional e comum em sistemas de biblioteca reais. Um `Livro` (título, ISBN, autor) é um conceito **abstrato** — "1984, de George Orwell". Um `Exemplar` é uma **cópia física** desse livro, que pode estar disponível ou emprestada. Sem essa separação, seria impossível modelar "a biblioteca tem 3 cópias de 1984, e 1 delas está emprestada".
- **Empréstimo aponta para Exemplar, não para Livro**: reforça a regra acima — um empréstimo é sempre de uma cópia física específica.
- **`data_devolucao` nula**: representa, de forma simples e direta, um empréstimo "em aberto" (ainda não devolvido) — vamos usar `IS NULL`/`IS NOT NULL` extensivamente nas consultas do próximo capítulo.

## Resumo do capítulo

- Modelamos um domínio de biblioteca com 5 entidades e relacionamentos reais (N:1 e 1:N).
- Separamos `Livro` (conceito) de `Exemplar` (cópia física), uma decisão de modelagem importante e didática.
- Organizamos a estrutura de pacotes por **feature**, não por camada técnica.
- Criamos todas as migrations do projeto final, incluindo dados de teste.

## Exercícios

1. Desenhe (em papel ou em uma ferramenta de sua preferência) o diagrama entidade-relacionamento completo deste domínio, incluindo tipos de coluna e chaves estrangeiras.
2. Explique, com suas palavras, por que `isbn` tem uma constraint `UNIQUE`, mas `titulo` não tem.
3. Pense em pelo menos duas outras entidades que poderiam ser adicionadas a este domínio (ex: `Editora`, `Reserva`) e esboce como elas se relacionariam com as existentes.
4. Por que os índices `idx_livro_autor_id`, `idx_exemplar_livro_id`, `idx_emprestimo_exemplar_id` e `idx_emprestimo_membro_id` foram criados nas colunas de chave estrangeira? Relacione sua resposta com o que foi estudado no Módulo 9 sobre índices.

## Desafio

Antes de avançar para o próximo capítulo (implementação), escreva **você mesmo**, à mão, os SQLs que acha que serão necessários para:

- Listar todos os livros de um autor específico.
- Verificar quantos exemplares de um livro estão disponíveis agora.
- Listar todos os empréstimos em aberto (não devolvidos) de um membro específico.

Guarde suas tentativas — vamos comparar com a implementação oficial no Capítulo 16.
