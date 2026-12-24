# Spring Boot REST API — Import Service

![Type: Java API reference](https://img.shields.io/badge/Type-Java%20API%20reference-305B82?style=flat-square) ![Stack: Java](https://img.shields.io/badge/Stack-Java-475569?style=flat-square) ![Stack: Spring Boot](https://img.shields.io/badge/Stack-Spring%20Boot-475569?style=flat-square) ![Stack: Maven](https://img.shields.io/badge/Stack-Maven-475569?style=flat-square) ![Stack: REST](https://img.shields.io/badge/Stack-REST-475569?style=flat-square)

> A small Spring Boot 2.4.5 service with an importer controller and service layer. `GET /import/load` returns the string `success`.

## Why this repository exists

A minimal example for learning API routing, dependency injection, testing, build automation and service deployment.

## Architecture / workflow

```mermaid
flowchart LR
    A[GET /import/load] --> B[ImporterController]
    B --> C[ImporterService]
    C --> D[success]
```

## Technology stack

- Java
- Spring Boot
- Maven
- REST

## Repository guide

| File or directory | What it contains |
| :--- | :--- |
| [`src/main/java/com/demo`](src/main/java/com/demo) | Application/controller/service code |
| [`src/main/resources/application.properties`](src/main/resources/application.properties) | Application configuration |
| [`src/test`](src/test) | Application tests |
| [`pom.xml`](pom.xml) | Maven build |
| [`mservicedevopstestv1.pdf`](mservicedevopstestv1.pdf) | Original exercise brief |

## Getting started

Use a compatible JDK and installed Maven. The checkout contains wrapper scripts but does not include the wrapper configuration, so use installed Maven.

```bash
mvn test
mvn spring-boot:run
```

In another terminal:

```bash
curl http://localhost:8080/import/load
```

Expected response from the inspected controller/service: `success`.

## Status & limitations

The endpoint is a stub, not a complete data ingestion service. Dependency modernization and runtime testing are pending.

## Attribution

Restored public fork of [SpringBoot-Rest](https://github.com/shivarajkonnur45/SpringBoot-Rest). Original commit history, upstream contributors, and any existing license remain intact. This README summarizes the checked-out materials; it does not claim sole authorship or production deployment.

---

[Repository directory and engineering profile](https://github.com/shivarajknr1997-hub)
