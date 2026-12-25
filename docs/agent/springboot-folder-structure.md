# Spring Boot REST API Folder Structure

A package-by-feature structure for a Java + Maven REST API. Replace `com.example.demo`, `user` and `order` with your own names.

## Project Tree

```text
demo/
├── .mvn/
├── mvnw
├── mvnw.cmd
├── pom.xml
├── README.md
├── .gitignore
└── src/
    ├── main/
    │   ├── java/com/example/demo/
    │   │   ├── DemoApplication.java
    │   │   ├── common/
    │   │   │   ├── config/
    │   │   │   │   ├── SecurityConfig.java
    │   │   │   │   └── OpenApiConfig.java
    │   │   │   ├── exception/
    │   │   │   │   ├── GlobalExceptionHandler.java
    │   │   │   │   └── ResourceNotFoundException.java
    │   │   │   └── util/
    │   │   ├── user/
    │   │   │   ├── UserController.java
    │   │   │   ├── UserService.java
    │   │   │   ├── UserRepository.java
    │   │   │   ├── User.java
    │   │   │   ├── UserMapper.java
    │   │   │   └── dto/
    │   │   │       ├── CreateUserRequest.java
    │   │   │       └── UserResponse.java
    │   │   └── order/
    │   │       ├── OrderController.java
    │   │       ├── OrderService.java
    │   │       ├── OrderRepository.java
    │   │       ├── Order.java
    │   │       ├── OrderMapper.java
    │   │       └── dto/
    │   │           ├── CreateOrderRequest.java
    │   │           └── OrderResponse.java
    │   └── resources/
    │       ├── application.yml
    │       ├── application-dev.yml
    │       ├── application-prod.yml
    │       └── db/migration/
    │           ├── V1__create_users_table.sql
    │           └── V2__create_orders_table.sql
    └── test/
        ├── java/com/example/demo/
        │   ├── user/
        │   │   ├── UserControllerTest.java
        │   │   ├── UserServiceTest.java
        │   │   └── UserRepositoryTest.java
        │   └── order/
        │       ├── OrderControllerTest.java
        │       ├── OrderServiceTest.java
        │       └── OrderRepositoryTest.java
        └── resources/
            └── application-test.yml
```

## Packages

| Package | Purpose |
|---|---|
| `common/config` | Bean definitions, security, CORS, API docs |
| `common/exception` | Shared exceptions and centralized error handling |
| `common/util` | Small stateless helpers |
| `user`, `order` | Everything belonging to one feature |

## Files in a Feature

| File | Purpose |
|---|---|
| `*Controller` | HTTP endpoints, request validation, status codes |
| `*Service` | Business logic and transaction boundaries |
| `*Repository` | Database access (Spring Data) |
| Entity (`User`, `Order`) | JPA mapping to a table |
| `*Mapper` | Conversion between entities and DTOs |
| `dto/` | Request and response objects |

## Request Flow

```text
Client → Controller → Service → Repository → Database
```

## Conventions

- Keep `DemoApplication.java` in the root package so component scanning finds every subpackage.
- A feature uses another feature through its service, not its repository.
- Keep classes package-private unless another package needs them.
- Put code in `common` only when it is not specific to one feature.
- Controllers call services, not repositories.
- Return DTOs from the API, not entities.
- Use constructor injection.
- Keep secrets out of `application*.yml`; use environment variables.
