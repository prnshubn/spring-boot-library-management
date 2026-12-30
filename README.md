# Library book API

REST API for creating, reading and updating books, built with Spring Boot and Spring Data JPA on an in-memory H2 database. Solution to a StackRoute assignment; the task is in [PROBLEM.md](PROBLEM.md).

## Stack

Java 11, Spring Boot 2.6, Spring Web, Spring Data JPA, H2, Maven.

## Endpoints

Base path `/api/books`, port `9000`.

| Method | Path | Description |
| ------ | ---- | ----------- |
| GET | `/` | List all books |
| GET | `/{bookId}` | Get one book |
| GET | `/author/{authorId}` | List books by an author |
| POST | `/` | Create a book |
| PUT | `/` | Update a book |

Duplicates and unknown ids raise `BookExistsException` and `BookNotFoundException`, mapped to HTTP errors in `ApiExceptionHandler`.

## Run

```sh
mvn spring-boot:run
mvn test
```
