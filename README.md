# 💳 simplified-elo-payment

A robust payment API inspired by the **Elo** ecosystem, developed to demonstrate mastery over advanced architectural patterns and modern software engineering best practices.

This project evolves traditional backend challenge concepts by implementing a rigorous separation of contexts and a highly testable, decoupled structure.

---

## 🏛️ Architecture & Design Patterns

The project is built following **Clean Architecture** and **Hexagonal Architecture (Ports and Adapters)** principles, ensuring the business logic remains independent of frameworks, databases, or external services.

* **DDD (Domain-Driven Design):** Organized into clear Bounded Contexts (**Users** and **Accounts**).
* **Hexagonal Architecture:** The application core communicates with the external world via Ports, making it easy to swap technologies (e.g., changing databases or external APIs) without affecting the domain.
* **Clean Code:** Focus on readability, semantic naming, and the Single Responsibility Principle (SRP).
* **Layered Security:** Robust authentication and authorization to protect financial transactions.

---

## 🛠️ Tech Stack

- **Java 25** ☕
- **Spring Boot 4** 🌱
- **Spring Security** 🛡️
- **PostgreSQL** 🐘
- **Docker Compose** 🐋
- **Actuator, Micrometer & Prometheus** (metrics and tracing) 📊
- **JWT** (JSON Web Token) 🔐
- **RestClient** (Synchronous Communication) 📡
- **JUnit 5 & Mockito** (Unit & Integration Testing) 🧪
- **Clean Architecture / Hexagonal / DDD** 🏛️

---

## 🔄 System Workflow

The API is divided into two main contexts that interact automatically:

### 1. Bounded Context: Users
Manages user identity and profiles.
- **Trigger:** When a new user registers (`POST /auth/register`), the system automatically triggers a request via **RestClient** to the Accounts context.
- **Security:** Integrated with **JWT** to ensure only authenticated users access sensitive resources.

### 2. Bounded Context: Accounts
Manages the financial ledger and balances.
- **Automated Provisioning:** Receives the call from the Users context and instantly creates a linked account.
- **Transactions:** Allows users to perform transfers between their receiving and payment accounts (P2P).
- **Validation:** Strict business rules to prevent negative balances or unauthorized transactions.

---

## 🧩 Hexagonal View

```mermaid
flowchart LR
    subgraph Users["Users context"]
        UC["api<br/>AuthenticationController"] --> US["application<br/>services"]
        US --> UD["domain<br/>User · IPortAccountProvider (port)"]
        UA["infrastructure<br/>AccountServiceClient (adapter)"] -.implements.-> UD
    end
    subgraph Accounts["Accounts context"]
        AC["api<br/>AccountController"] --> AS["application<br/>CreationService · TransactionService"]
        AS --> AD["domain<br/>Account · PaymentType"]
    end
    Client["Client"] -->|"POST /auth/register · /auth/login"| UC
    Client -->|"POST /account/payment"| AC
    UA -->|"RestClient: POST /account/create"| AC
    AS --> DB[(PostgreSQL)]
    US --> DB
```

## 🔌 Endpoints

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/auth/register` | Registers a user and automatically provisions their account |
| `POST` | `/auth/login` | Authenticates and returns a JWT |
| `POST` | `/account/create` | Creates an account (called by the Users context) |
| `POST` | `/account/payment` | Transfers money between accounts (P2P) |

## 📂 Project Structure

```
src/main/java/br/com/simplified_elo_payment/
├── user/                 # Bounded context: Users
│   ├── api/              # Controllers, DTOs, mappers
│   ├── application/      # Services and commands
│   ├── domain/           # Entities, ports, repositories, value objects
│   └── infrastructure/   # Adapters (RestClient), JPA, security
├── account/              # Bounded context: Accounts
│   ├── api/
│   ├── application/
│   ├── domain/
│   └── infrastructure/
├── common/               # Shared config, DTOs, exceptions and security
└── advice/               # Global exception handling
```

## 🚀 Running Locally

Create a PostgreSQL database named `elo`, then set the environment variables used in `application.properties`:

```sh
export POSTGRE_USERNAME=your-username
export POSTGRES_PASSWORD=your-password
export JWT_SECRET=your-secret

./mvnw spring-boot:run
```

Metrics are exposed at `/actuator/prometheus` and health at `/actuator/health`.

---

Made with ❤️ and **Java** by [VitorLougon](https://github.com/LougonVitor)! 🚀
