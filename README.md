# wpg

> web playground

A Spring Boot playground project for experimenting with backend libraries and integrations.

## Tech stack

+ Java 27
+ [Spring Boot 4.x](https://spring.io/projects/spring-boot) (Web MVC, JPA, Validation, Actuator, Kafka)
+ [jOOQ](https://www.jooq.org/) + PostgreSQL
+ Flyway
+ Redis / Redisson / ShedLock / PageHelper
+ Kafka
+ Lombok, Guava, Gson, Hutool, Fastjson2, Failsafe, j2html, Fesod Sheet and more

Dependency versions are managed in [`gradle/libs.versions.toml`](gradle/libs.versions.toml).

## Project layout

```
src/main/java/com/example/wpg/
├── codegen/       # jOOQ code generator
├── common/        # shared infrastructure (e.g. structured logging)
├── config/        # jOOQ / Redis configuration
├── controller/    # REST controllers
├── db/            # generated jOOQ classes
├── model/         # domain models
├── repo/          # repositories
├── service/       # business services
└── util/          # utilities (HTTP, Excel, Kafka, ...)
src/main/resources/
├── application.yml
└── db/migration/  # Flyway migrations
kafka/docker-compose.yml
```

## Environment setup

1. Deploy PostgreSQL, Redis and ClickHouse with Docker

    ```shell
    docker pull postgres:17.5
    docker run --name pg17d5 -e POSTGRES_PASSWORD=whatever -p 5432:5432 -d postgres:17.5
    ```

    ```shell
    docker pull redis:8.2-alpine
    docker run -itd --name redis-pg -p 6379:6379 redis:8.2-alpine
    ```

    ```shell
    docker pull clickhouse/clickhouse-server
    docker run -d -p 18123:8123 -p 19000:9000 -e CLICKHOUSE_PASSWORD=changeme --name some-clickhouse-server --ulimit nofile=262144:262144 clickhouse/clickhouse-server
    ```

2. Optional: start Kafka

    ```shell
    docker compose -f kafka/docker-compose.yml up -d
    ```

3. Initialize database schema

    ```shell
    ./gradlew flywayMigrate -i
    ```

## Build & run

```shell
./gradlew build
./gradlew bootRun
```

The application starts on port `8080` by default. Database connection, Redis and Flyway settings live in
[`src/main/resources/application.yml`](src/main/resources/application.yml) and `build.gradle.kts`.
