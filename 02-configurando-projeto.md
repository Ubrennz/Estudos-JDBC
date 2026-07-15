# Capítulo 2 — Configurando o Projeto (Gradle Kotlin DSL + Spring Boot 4 + PostgreSQL)

## Objetivos

- Criar um projeto Spring Boot 4 do zero, usando Gradle Kotlin DSL (nunca Maven).
- Configurar a dependência `spring-boot-starter-jdbc` e o driver PostgreSQL.
- Subir um banco PostgreSQL local via Docker Compose.
- Configurar o `application.yml` com as credenciais de conexão.
- Rodar a aplicação no IntelliJ IDEA e confirmar que a conexão com o banco funciona.

## Pré-requisitos

- Capítulo 1 concluído.
- Docker e Docker Compose instalados (ou PostgreSQL instalado localmente).
- JDK 21 instalado e configurado no IntelliJ IDEA.
- IntelliJ IDEA (Community ou Ultimate).

## Explicação curta

Diferente de um projeto Maven (`pom.xml`), um projeto Gradle com Kotlin DSL usa o arquivo `build.gradle.kts`, escrito em Kotlin, com tipagem estática e autocomplete no IntelliJ. Vamos criar a estrutura manualmente (sem usar o Spring Initializr via navegador), para você entender **exatamente** o que cada linha faz.

O Spring Boot 4.0 (GA desde novembro de 2025) é construído sobre o Spring Framework 7 e tem baseline em Java 17, com suporte total a Java 21 e Java 25 — por isso vamos usar Java 21 neste curso, como pedido.

## Passo 1 — Estrutura de diretórios

Crie a seguinte estrutura de pastas manualmente (ou deixe o IntelliJ criar ao importar o `build.gradle.kts`):

```
curso-spring-jdbc-api/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── docker-compose.yml
└── src/
    └── main/
        ├── java/
        │   └── com/cursospringjdbc/api/
        │       └── CursoSpringJdbcApiApplication.java
        └── resources/
            └── application.yml
```

## Passo 2 — `settings.gradle.kts`

Arquivo: `settings.gradle.kts`

```kotlin
rootProject.name = "curso-spring-jdbc-api"
```

## Passo 3 — `build.gradle.kts`

Arquivo: `build.gradle.kts`

```kotlin
import org.springframework.boot.gradle.tasks.bundling.BootJar

plugins {
    java
    id("org.springframework.boot") version "4.0.0"
    id("io.spring.dependency-management") version "1.1.7"
}

group = "com.cursospringjdbc"
version = "0.0.1-SNAPSHOT"
description = "Curso completo de Spring JDBC"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    // Núcleo do Spring JDBC (JdbcTemplate, NamedParameterJdbcTemplate, DataSource, transações)
    implementation("org.springframework.boot:spring-boot-starter-jdbc")

    // Para expor API REST (Módulo 4 em diante)
    implementation("org.springframework.boot:spring-boot-starter-web")

    // Validação de DTOs (@Valid, @NotNull etc.)
    implementation("org.springframework.boot:spring-boot-starter-validation")

    // Driver JDBC do PostgreSQL — implementação real de java.sql.Driver
    runtimeOnly("org.postgresql:postgresql")

    // Migrations de banco de dados (versionamento do schema)
    implementation("org.flywaydb:flyway-core")
    implementation("org.flywaydb:flyway-database-postgresql")

    // Testes
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.testcontainers:junit-jupiter")
    testImplementation("org.testcontainers:postgresql")
}

dependencyManagement {
    imports {
        mavenBom("org.testcontainers:testcontainers-bom:1.20.4")
    }
}

tasks.withType<Test> {
    useJUnitPlatform()
}

tasks.named<BootJar>("bootJar") {
    archiveFileName.set("curso-spring-jdbc-api.jar")
}
```

Note que **não usamos** `spring-boot-starter-data-jpa` nem Hibernate — este curso é 100% Spring JDBC puro (com `JdbcTemplate`/`NamedParameterJdbcTemplate`). Incluímos o Flyway porque, em um projeto profissional sem JPA, **você** é responsável por versionar o schema do banco — o Hibernate não vai criar tabelas automaticamente para você (e isso é uma boa prática mesmo quando se usa JPA).

## Passo 4 — `gradle.properties`

Arquivo: `gradle.properties`

```properties
org.gradle.jvmargs=-Xmx2048M
org.gradle.caching=true
org.gradle.parallel=true
```

## Passo 5 — Subindo o PostgreSQL com Docker Compose

Arquivo: `docker-compose.yml`

```yaml
services:
  postgres:
    image: postgres:17
    container_name: curso-spring-jdbc-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: curso_spring_jdbc
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - curso-spring-jdbc-data:/var/lib/postgresql/data

volumes:
  curso-spring-jdbc-data:
```

Suba o banco com:

```bash
docker compose up -d
```

Verifique se subiu corretamente:

```bash
docker compose ps
```

Você deve ver o container `curso-spring-jdbc-postgres` com status `running`.

## Passo 6 — `application.yml`

Arquivo: `src/main/resources/application.yml`

```yaml
spring:
  application:
    name: curso-spring-jdbc-api

  datasource:
    url: jdbc:postgresql://localhost:5432/curso_spring_jdbc
    username: postgres
    password: postgres
    driver-class-name: org.postgresql.Driver
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 30000
      pool-name: CursoSpringJdbcPool

  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true

server:
  port: 8080

logging:
  level:
    org.springframework.jdbc.core: DEBUG
```

Repare no bloco `hikari`: o Spring Boot já traz o **HikariCP** (o pool de conexões mais usado no ecossistema Spring) como dependência transitiva do `spring-boot-starter-jdbc`. É exatamente esse pool que resolve, de forma automática, o problema "6" que vimos no Capítulo 1 (gerenciamento manual de pool de conexões).

O nível de log `DEBUG` em `org.springframework.jdbc.core` é extremamente útil durante o aprendizado: ele imprime, no console, **cada SQL executado pelo `JdbcTemplate`**, incluindo os parâmetros. Vamos usar isso constantemente para entender o que está acontecendo por baixo dos panos.

## Passo 7 — Classe principal da aplicação

Arquivo: `src/main/java/com/cursospringjdbc/api/CursoSpringJdbcApiApplication.java`

```java
package com.cursospringjdbc.api;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class CursoSpringJdbcApiApplication {

    public static void main(String[] args) {
        SpringApplication.run(CursoSpringJdbcApiApplication.class, args);
    }
}
```

## Passo 8 — Primeira migration com Flyway

Crie a pasta `src/main/resources/db/migration` e, dentro dela, o arquivo:

Arquivo: `src/main/resources/db/migration/V1__criar_tabela_produto.sql`

```sql
CREATE TABLE produto (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    preco NUMERIC(10, 2) NOT NULL CHECK (preco >= 0),
    criado_em TIMESTAMP NOT NULL DEFAULT NOW()
);

INSERT INTO produto (nome, preco) VALUES
    ('Teclado Mecânico', 350.00),
    ('Mouse Gamer', 180.00),
    ('Monitor 27 polegadas', 1450.00),
    ('Cadeira Ergonômica', 2200.00),
    ('Headset Bluetooth', 90.00);
```

O Flyway executa esse arquivo automaticamente na inicialização da aplicação (por conta de `spring.flyway.enabled: true`), criando a tabela e populando com dados de teste — nada de rodar SQL manualmente no cliente do banco.

## Passo 9 — Rodando o projeto no IntelliJ IDEA

1. Abra o IntelliJ IDEA e escolha **Open**, selecionando a pasta raiz do projeto (onde está o `build.gradle.kts`).
2. O IntelliJ vai detectar automaticamente o projeto Gradle e baixar as dependências (aguarde a sincronização, visível na barra inferior).
3. Confirme que o **Project SDK** está configurado para Java 21: `File > Project Structure > Project > SDK`.
4. Localize a classe `CursoSpringJdbcApiApplication` e clique no ícone verde de "play" ao lado do método `main`.
5. Observe o console: você deve ver logs do Flyway (`Migrating schema "public" to version "1"`) e, em seguida, o log padrão do Spring Boot informando que a aplicação subiu na porta `8080`.

Se aparecer um erro de conexão recusada (`Connection refused`), confirme que o container do PostgreSQL está rodando (`docker compose ps`) e que a porta `5432` não está sendo usada por outra instância de PostgreSQL na sua máquina.

## Resumo do capítulo

- Criamos um projeto Spring Boot 4.0 usando exclusivamente Gradle Kotlin DSL, sem Maven.
- Configuramos `spring-boot-starter-jdbc` (que traz `JdbcTemplate` e HikariCP) e o driver `org.postgresql:postgresql`.
- Subimos um PostgreSQL real via Docker Compose, sem depender de instalação manual.
- Usamos Flyway para versionar o schema do banco (tabela `produto` criada e populada via migration).
- Configuramos `application.yml` com DataSource, pool HikariCP e logging de SQL.
- Rodamos a aplicação no IntelliJ e confirmamos a subida sem erros.

## Exercícios

1. Explique, com suas palavras, por que precisamos declarar `runtimeOnly("org.postgresql:postgresql")` mesmo usando `spring-boot-starter-jdbc`.
2. Qual a função do Flyway neste projeto? O que aconteceria se você apagasse o arquivo `V1__criar_tabela_produto.sql` e reiniciasse a aplicação (banco já migrado)?
3. Altere o nível de log de `org.springframework.jdbc.core` para `INFO` e reinicie a aplicação. O que muda no console?
4. Adicione mais 3 produtos na migration `V1` e reinicie a aplicação com o banco **zerado** (dica: `docker compose down -v` remove o volume). Confirme que os novos produtos aparecem.

## Desafio

Crie uma segunda migration, `V2__criar_tabela_categoria.sql`, que:

- Cria uma tabela `categoria` com `id` (BIGSERIAL) e `nome` (VARCHAR NOT NULL UNIQUE).
- Adiciona uma coluna `categoria_id BIGINT` na tabela `produto`, com uma foreign key para `categoria(id)`.
- Insere ao menos 3 categorias e associa os produtos existentes a elas (via `UPDATE`).

Não rode ainda se tiver dúvida sobre `ALTER TABLE` — vamos usar exatamente esse tipo de relacionamento no Módulo 5 (SQL avançado com JOIN). Guarde sua tentativa; vamos revisá-la mais adiante no curso.
